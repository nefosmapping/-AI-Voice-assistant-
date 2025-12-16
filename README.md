Не знаю почему я не решил найти уже готового помощника.
Я пошёл к моему любимому DeepSeek-у, в первом чате подобрал подходящую сборку для слабого железа. А именно: ocra-mini:3b (используется ollama), Vosk (маленькая модель) для распознавания речи, и Silero TTS. Для поиска в интернете (у меня используется хром) нужен Chrome Web Driver. Но я не разобрался как его нормально поставить)

Пайтон код:

```py
#!/usr/bin/env python3
"""
Голосовой помощник "Крым" - Расширенная версия.
Функции: голосовое управление, интернет-поиск, создание файлов, визуальная индикация.
"""

import os
import json
import sys
import time
import logging
import subprocess
import threading
import queue
import webbrowser
from datetime import datetime, timedelta
from pathlib import Path

import torch
import sounddevice as sd
import vosk
import pyaudio
import ollama
from pynput import keyboard
from tkinter import Tk, Canvas
import requests

# ==================== КОНФИГУРАЦИЯ ====================
class Config:
    # Аудио
    SAMPLE_RATE = 16000
    CHUNK_SIZE = 4000
    VOSK_MODEL_PATH = "models/vosk-model-ru-0.22"  # Путь к модели Vosk
    
    # Модель Ollama
    OLLAMA_MODEL = "orca-mini:3b"
    OLLAMA_BASE_URL = "http://localhost:11434"
    
    # TTS Silero
    TTS_DEVICE = torch.device('cpu')
    TTS_MODEL_NAME = 'silero_tts'
    TTS_LANGUAGE = 'ru'
    TTS_SPEAKER = 'aidar'
    TTS_SAMPLE_RATE = 24000
    
    # Ключевое слово
    WAKE_WORD = "крым"
    
    # Пути и файлы
    LOG_DIR = "logs"
    LOG_FILE = "assistant_log.json"
    DESKTOP_PATH = Path.home() / "Рабочий стол"
    
    # Интернет-поиск
    SEARCH_RESULTS_COUNT = 3  # Сколько сайтов просматривать
    MIN_CONTENT_LENGTH = 200  # Минимальная длина текста с сайта
    
    # Визуальная индикация
    OVERLAY_SIZE = 100
    OVERLAY_COLOR = "#2a7fff"
    OVERLAY_ALPHA = 0.7

# ==================== ЛОГГЕР ====================
class AssistantLogger:
    def __init__(self):
        os.makedirs(Config.LOG_DIR, exist_ok=True)
        self.log_file = os.path.join(Config.LOG_DIR, Config.LOG_FILE)
        self._clean_old_logs()
    
    def log(self, event_type, data):
        entry = {
            "timestamp": datetime.now().isoformat(),
            "type": event_type,
            "data": data
        }
        try:
            with open(self.log_file, "a", encoding="utf-8") as f:
                f.write(json.dumps(entry, ensure_ascii=False, separators=(',', ':')) + "\n")
        except Exception as e:
            print(f"Ошибка записи лога: {e}")
    
    def _clean_old_logs(self):
        try:
            cutoff_time = datetime.now() - timedelta(days=2)
            for log_file in os.listdir(Config.LOG_DIR):
                file_path = os.path.join(Config.LOG_DIR, log_file)
                if os.path.isfile(file_path):
                    mtime = datetime.fromtimestamp(os.path.getmtime(file_path))
                    if mtime < cutoff_time:
                        os.remove(file_path)
        except Exception as e:
            print(f"Ошибка очистки логов: {e}")

# ==================== ВИЗУАЛЬНАЯ ИНДИКАЦИЯ ====================
class VisualOverlay:
    def __init__(self):
        self.root = Tk()
        self.root.overrideredirect(True)
        self.root.attributes('-topmost', True)
        self.root.attributes('-alpha', Config.OVERLAY_ALPHA)
        self.root.geometry(f"{Config.OVERLAY_SIZE}x{Config.OVERLAY_SIZE}+{self.root.winfo_screenwidth()-Config.OVERLAY_SIZE-20}+20")
        self.root.configure(bg='')
        
        self.canvas = Canvas(self.root, width=Config.OVERLAY_SIZE, height=Config.OVERLAY_SIZE, highlightthickness=0)
        self.canvas.pack()
        self.circle = self.canvas.create_oval(10, 10, Config.OVERLAY_SIZE-10, Config.OVERLAY_SIZE-10, 
                                             fill=Config.OVERLAY_COLOR, outline="")
        
        self.pulse_phase = 0
        self.is_visible = False
    
    def show(self):
        if not self.is_visible:
            self.is_visible = True
            self.root.deiconify()
            threading.Thread(target=self._pulse_animation, daemon=True).start()
    
    def hide(self):
        if self.is_visible:
            self.is_visible = False
            self.root.withdraw()
    
    def _pulse_animation(self):
        while self.is_visible:
            self.pulse_phase = (self.pulse_phase + 0.1) % (2 * 3.14159)
            scale = 0.8 + 0.2 * abs(self.pulse_phase)
            new_size = Config.OVERLAY_SIZE * scale
            
            x1 = (Config.OVERLAY_SIZE - new_size) / 2
            y1 = (Config.OVERLAY_SIZE - new_size) / 2
            x2 = x1 + new_size
            y2 = y1 + new_size
            
            self.canvas.coords(self.circle, x1, y1, x2, y2)
            self.root.update()
            time.sleep(0.05)
    
    def run(self):
        self.root.withdraw()
        threading.Thread(target=self.root.mainloop, daemon=True).start()

# ==================== ПОИСК В ИНТЕРНЕТЕ ====================
class InternetSearcher:
    @staticmethod
    def has_internet_connection():
        """Проверяет наличие интернет-соединения."""
        try:
            requests.get("https://duckduckgo.com", timeout=3)
            return True
        except:
            return False
    
    @staticmethod
    def search_web(query, max_results=Config.SEARCH_RESULTS_COUNT):
        """
        Ищет информацию в интернете используя requests и простой парсинг.
        Возвращает объединенный текст с найденных страниц.
        """
        if not InternetSearcher.has_internet_connection():
            return None
        
        try:
            search_url = f"https://html.duckduckgo.com/html/?q={requests.utils.quote(query)}"
            headers = {'User-Agent': 'Mozilla/5.0'}
            response = requests.get(search_url, headers=headers, timeout=10)
            
            # Простой парсинг результатов (упрощенный)
            from bs4 import BeautifulSoup
            soup = BeautifulSoup(response.text, 'html.parser')
            
            all_text = []
            results = soup.find_all('a', class_='result__url', limit=max_results)
            
            for result in results:
                try:
                    link = result.get('href')
                    if link and link.startswith('http'):
                        # Получаем текст с сайта
                        page_response = requests.get(link, headers=headers, timeout=5)
                        page_soup = BeautifulSoup(page_response.text, 'html.parser')
                        
                        # Удаляем скрипты и стили
                        for script in page_soup(["script", "style"]):
                            script.decompose()
                        
                        text = page_soup.get_text()
                        lines = (line.strip() for line in text.splitlines())
                        chunks = (phrase.strip() for line in lines for phrase in line.split("  "))
                        text = ' '.join(chunk for chunk in chunks if chunk)
                        
                        if len(text) > Config.MIN_CONTENT_LENGTH:
                            all_text.append(f"[Источник: {link}]\n{text[:1000]}...\n")
                except Exception as e:
                    continue
            
            return "\n".join(all_text) if all_text else "Не удалось получить информацию с сайтов."
        
        except Exception as e:
            return f"Ошибка поиска: {str(e)}"

# ==================== ТЕКСТ В РЕЧЬ ====================
class TTSManager:
    def __init__(self):
        self.model = None
        self._init_model()
    
    def _init_model(self):
        try:
            torch.hub._validate_not_a_forked_repo = lambda a, b, c: True
            self.model, _ = torch.hub.load(
                repo_or_dir='snakers4/silero-models',
                model=Config.TTS_MODEL_NAME,
                language=Config.TTS_LANGUAGE,
                speaker=Config.TTS_SPEAKER
            )
            self.model.to(Config.TTS_DEVICE)
        except Exception as e:
            print(f"Ошибка загрузки TTS модели: {e}")
            self.model = None
    
    def speak(self, text, play_sound=True):
        if not self.model:
            print(f"(TTS отключен): {text}")
            return
        
        try:
            audio = self.model.apply_tts(
                text=text[:500],  # Ограничиваем длину
                speaker=Config.TTS_SPEAKER,
                sample_rate=Config.TTS_SAMPLE_RATE
            )
            sd.play(audio, Config.TTS_SAMPLE_RATE)
            sd.wait()
        except Exception as e:
            print(f"Ошибка воспроизведения: {e}")
    
    @staticmethod
    def play_beep(freq=800, duration=0.1):
        """Воспроизводит звуковой сигнал."""
        try:
            samples = freq * duration
            t = np.linspace(0, duration, int(samples), False)
            wave = 0.5 * np.sin(2 * np.pi * freq * t)
            sd.play(wave, samplerate=44100)
            sd.wait()
        except:
            # Простой fallback
            print("\a")  # Системный бип

# ==================== ОБРАБОТКА КОМАНД ====================
class CommandProcessor:
    def __init__(self, ollama_client, tts_manager, logger):
        self.ollama = ollama_client
        self.tts = tts_manager
        self.logger = logger
        
        # Команды для программ
        self.programs = {
            "chrome": "google-chrome",
            "telegram": "telegram-desktop",
            "minecraft": "minecraft-launcher",
            "браузер": "google-chrome",
        }
        
        # Команды для сайтов
        self.sites = {
            "youtube": "https://youtube.com",
            "вконтакте": "https://vk.com",
            "яндекс": "https://yandex.ru",
            "гугл": "https://google.com",
        }
    
    def process(self, command_text):
        self.logger.log("command", {"text": command_text})
        print(f"📋 Команда: {command_text}")
        
        # 1. Проверка на специальные команды
        response = self._check_special_commands(command_text.lower())
        if response:
            return response
        
        # 2. Проверка на необходимость поиска в интернете
        use_internet = self._should_use_internet(command_text)
        
        # 3. Выполнение поиска или генерация ответа
        if use_internet:
            has_connection = InternetSearcher.has_internet_connection()
            if has_connection:
                # Воспроизводим звук перед поиском
                self.tts.play_beep(600, 0.05)
                time.sleep(0.05)
                self.tts.play_beep(600, 0.05)
                
                search_result = InternetSearcher.search_web(command_text)
                if search_result and search_result != "Не удалось получить информацию с сайтов.":
                    prompt = f"Используй эту информацию из интернета для ответа: {search_result}\n\nЗапрос: {command_text}\nОтветь кратко:"
                    response = self.ollama.generate(prompt)
                    return f"Согласно найденной информации: {response}"
                else:
                    # Если поиск не дал результатов, используем обычную генерацию
                    self.tts.play_beep(400, 0.3)  # Сигнал о проблеме
                    response = self.ollama.generate(command_text)
                    return f"Не удалось найти актуальную информацию. {response}"
            else:
                # Нет интернета - особый сигнал
                self.tts.play_beep(400, 0.1)
                time.sleep(0.1)
                self.tts.play_beep(400, 0.1)
                response = self.ollama.generate(command_text)
                return f"⚠️ Нет подключения к интернету. Отвечаю без актуальных данных: {response}"
        else:
            # Обычная генерация без интернета
            response = self.ollama.generate(command_text)
            return response
    
    def _check_special_commands(self, command):
        # Создание файла
        if "создай файл" in command or "запиши в файл" in command or "текстовый файл" in command:
            return self._create_text_file(command)
        
        # Запуск программ
        for key, program in self.programs.items():
            if key in command and ("открой" in command or "запусти" in command):
                try:
                    subprocess.Popen([program], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
                    return f"Запускаю {key}"
                except Exception as e:
                    return f"Не удалось запустить {key}: {e}"
        
        # Открытие сайтов
        for key, url in self.sites.items():
            if key in command and ("открой" in command or "перейди" in command):
                webbrowser.open(url)
                return f"Открываю {key}"
        
        return None
    
    def _should_use_internet(self, command):
        """Определяет, требуется ли для запроса поиск в интернете."""
        internet_keywords = [
            "погод", "курс", "новост", "котик", "сейчас", "сегодня",
            "сколько стоит", "где находится", "какая температура",
            "используй интернет", "найди в интернете", "поищи в сети"
        ]
        
        command_lower = command.lower()
        for keyword in internet_keywords:
            if keyword in command_lower:
                return True
        return False
    
    def _create_text_file(self, command):
        try:
            # Определяем тему для файла
            theme = "заметка"
            if "войн" in command:
                theme = "вторая мировая война"
            elif "погод" in command:
                theme = "погода"
            elif "список" in command:
                theme = "список дел"
            
            # Генерируем содержание
            if "используй интернет" in command.lower() and InternetSearcher.has_internet_connection():
                search_result = InternetSearcher.search_web(theme, max_results=2)
                if search_result:
                    content = f"Информация по теме '{theme}':\n\n{search_result[:2000]}"
                else:
                    content = self.ollama.generate(f"Напиши подробно о {theme}")
            else:
                content = self.ollama.generate(f"Напиши подробный текст о {theme}")
            
            # Создаем файл
            timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
            filename = Config.DESKTOP_PATH / f"крым_{theme.replace(' ', '_')}_{timestamp}.txt"
            
            with open(filename, "w", encoding="utf-8") as f:
                f.write(content)
            
            return f"Создал файл {filename.name} на рабочем столе с информацией о {theme}"
        
        except Exception as e:
            return f"Ошибка создания файла: {e}"

# ==================== ОСНОВНОЙ КЛАСС ПОМОЩНИКА ====================
class CrimeAssistant:
    def __init__(self):
        self.is_running = True
        self.is_listening = True
        
        # Инициализация компонентов
        self.logger = AssistantLogger()
        self.tts = TTSManager()
        self.overlay = VisualOverlay()
        self.ollama = ollama.Client(host=Config.OLLAMA_BASE_URL)
        self.processor = CommandProcessor(self.ollama, self.tts, self.logger)
        
        # Очередь для обработки команд
        self.command_queue = queue.Queue()
        
        # Запуск визуальной индикации в отдельном потоке
        self.overlay.run()
        
        print("🔄 Инициализация голосового помощника 'Крым'...")
    
    def setup_audio(self):
        """Настройка аудиовхода через Vosk."""
        try:
            if not os.path.exists(Config.VOSK_MODEL_PATH):
                print(f"❌ Модель Vosk не найдена по пути: {Config.VOSK_MODEL_PATH}")
                print("📥 Скачайте модель: https://alphacephei.com/vosk/models")
                print("💡 И распакуйте в папку 'models' рядом со скриптом")
                return None
            
            model = vosk.Model(Config.VOSK_MODEL_PATH)
            recognizer = vosk.KaldiRecognizer(model, Config.SAMPLE_RATE)
            
            audio = pyaudio.PyAudio()
            stream = audio.open(
                format=pyaudio.paInt16,
                channels=1,
                rate=Config.SAMPLE_RATE,
                input=True,
                frames_per_buffer=Config.CHUNK_SIZE
            )
            
            return {"recognizer": recognizer, "stream": stream, "audio": audio}
        
        except Exception as e:
            print(f"❌ Ошибка настройки аудио: {e}")
            return None
    
    def listen_for_wake_word(self, audio_components):
        """Прослушивает ключевое слово 'Крым'."""
        recognizer = audio_components["recognizer"]
        stream = audio_components["stream"]
        
        print(f"🎤 Ожидание слова '{Config.WAKE_WORD}'...")
        
        while self.is_running and self.is_listening:
            try:
                data = stream.read(Config.CHUNK_SIZE, exception_on_overflow=False)
                
                if recognizer.AcceptWaveform(data):
                    result = json.loads(recognizer.Result())
                    text = result.get("text", "").lower()
                    
                    if Config.WAKE_WORD in text:
                        # Звуковой и визуальный сигнал активации
                        self.tts.play_beep(800, 0.1)
                        self.overlay.show()
                        
                        print(f"✅ Активировано! Полная фраза: '{text}'")
                        
                        # Извлекаем команду после ключевого слова
                        parts = text.split(Config.WAKE_WORD, 1)
                        if len(parts) > 1 and parts[1].strip():
                            return parts[1].strip()
                        else:
                            # Если команда не сказана сразу, слушаем дальше
                            return self._listen_for_command(audio_components)
                
                # Также проверяем частичные результаты для более быстрой реакции
                partial = json.loads(recognizer.PartialResult())
                partial_text = partial.get("partial", "").lower()
                if Config.WAKE_WORD in partial_text:
                    # Быстрая реакция на частичное совпадение
                    self.tts.play_beep(800, 0.1)
                    self.overlay.show()
                    
                    # Ждем завершения фразы
                    time.sleep(0.5)
                    return self._listen_for_command(audio_components)
            
            except Exception as e:
                print(f"Ошибка распознавания: {e}")
                break
        
        return ""
    
    def _listen_for_command(self, audio_components):
        """Слушает команду после активации."""
        recognizer = audio_components["recognizer"]
        stream = audio_components["stream"]
        
        print("🎤 Слушаю команду...")
        command_parts = []
        last_activity = time.time()
        
        while time.time() - last_activity < 2.0:  # Ждем 2 секунды тишины
            try:
                data = stream.read(Config.CHUNK_SIZE, exception_on_overflow=False)
                
                if recognizer.AcceptWaveform(data):
                    result = json.loads(recognizer.Result())
                    text = result.get("text", "").strip()
                    if text:
                        command_parts.append(text)
                        last_activity = time.time()
                        print(f"📝 Часть команды: {text}")
                
                # Проверяем частичные результаты
                partial = json.loads(recognizer.PartialResult())
                partial_text = partial.get("partial", "").strip()
                if partial_text:
                    last_activity = time.time()
            
            except Exception as e:
                print(f"Ошибка прослушивания: {e}")
                break
        
        # Скрываем индикатор после прослушивания
        self.overlay.hide()
        
        full_command = " ".join(command_parts)
        if full_command:
            print(f"📋 Полная команда: {full_command}")
        
        return full_command
    
    def process_command_async(self, command):
        """Обрабатывает команду в отдельном потоке."""
        if not command:
            return
        
        def process():
            try:
                response = self.processor.process(command)
                if response:
                    print(f"🤖 Крым: {response}")
                    self.tts.speak(response)
                    self.logger.log("response", {"text": response})
            except Exception as e:
                error_msg = f"Ошибка обработки: {e}"
                print(error_msg)
                self.tts.speak("Произошла ошибка при обработке запроса")
                self.logger.log("error", {"message": error_msg})
        
        threading.Thread(target=process, daemon=True).start()
    
    def setup_hotkeys(self):
        """Настройка горячих клавиш Shift+Q для отключения/включения микрофона."""
        def on_activate():
            self.is_listening = not self.is_listening
            status = "включен" if self.is_listening else "выключен"
            print(f"🎤 Микрофон {status}")
            self.tts.speak(f"Микрофон {status}")
            return False
        
        hotkey = keyboard.GlobalHotKeys({'<shift>+q': on_activate})
        hotkey.start()
        return hotkey
    
    def run(self):
        """Основной цикл работы помощника."""
        print("\n" + "="*50)
        print("🎧 Голосовой помощник 'Крым' запущен!")
        print("💡 Скажите 'Крым' для активации")
        print("🔇 Нажмите Shift+Q для выключения/включения микрофона")
        print("🛑 Ctrl+C для выхода")
        print("="*50 + "\n")
        
        self.tts.speak("Голосовой помощник Крым запущен. Готов к работе.")
        
        # Настройка аудио
        audio_components = self.setup_audio()
        if not audio_components:
            print("❌ Не удалось инициализировать аудио. Завершение работы.")
            return
        
        # Настройка горячих клавиш
        hotkey_listener = self.setup_hotkeys()
        
        try:
            while self.is_running:
                if self.is_listening:
                    command = self.listen_for_wake_word(audio_components)
                    if command:
                        self.process_command_async(command)
                else:
                    time.sleep(0.1)
        
        except KeyboardInterrupt:
            print("\n🛑 Завершение работы...")
        
        finally:
            self.is_running = False
            self.cleanup(audio_components, hotkey_listener)
    
    def cleanup(self, audio_components, hotkey_listener):
        """Очистка ресурсов."""
        if audio_components:
            audio_components["stream"].stop_stream()
            audio_components["stream"].close()
            audio_components["audio"].terminate()
        
        if hotkey_listener:
            hotkey_listener.stop()
        
        print("✅ Ресурсы освобождены. До свидания!")

# ==================== ЗАПУСК ====================
if __name__ == "__main__":
    # Проверка зависимостей
    try:
        import numpy as np
    except ImportError:
        print("❌ Установите numpy: pip install numpy")
        sys.exit(1)
    
    # Создаём необходимые папки
    os.makedirs("models", exist_ok=True)
    os.makedirs("logs", exist_ok=True)
    
    # Проверяем наличие модели Vosk
    if not os.path.exists(Config.VOSK_MODEL_PATH):
        print("\n⚠️  Внимание: модель Vosk не найдена!")
        print("Для работы распознавания речи:")
        print("1. Скачайте русскую модель с https://alphacephei.com/vosk/models")
        print("2. Выберите 'vosk-model-ru-0.22' (маленькая модель)")
        print("3. Распакуйте архив в папку 'models' рядом со скриптом")
        print("4. Должен быть путь: models/vosk-model-ru-0.22/")
        print("\nПродолжаем с ограниченным функционалом...\n")
    
    # Запуск помощника
    assistant = CrimeAssistant()
    assistant.run()
    ```
