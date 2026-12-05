# Automated-Assistant

A Windows voice assistant ("Munki") that listens to spoken commands, opens websites, tells the time, chats through OpenAI, and scrapes AMD engineering job openings with Selenium.

## Features

- Speech input via Google Speech Recognition (`speech_recognition`, language `en-in`) and spoken replies via Windows SAPI (`win32com`).
- Voice commands handled in `main.py`:
  - "Open youtube / wikipedia / google" opens the site in the default browser.
  - "the time" speaks the current time.
  - "open valorant" launches the Riot Client through Explorer (hard-coded path).
  - "Using artificial intelligence ..." sends the prompt to OpenAI and saves the reply to `openAI/<prompt>.txt`.
  - "search jobs" then "amd" reads the first 5 openings found by the scraper.
  - "reset chat" clears chat history; "Quit" exits.
  - Anything else offers a conversational chat with GPT (`text-davinci-003`, via the legacy `openai.Completion` API).
- `Testing/access.py` is a Selenium `webdriver.Chrome` subclass that opens `careers.amd.com`, picks the Engineering category, applies location filters (India / Bangalore defaults) and collects job listings. XPaths and the URL live in `Testing/constants.py`.

## Tech stack

Python 3, `SpeechRecognition` (plus PyAudio for the microphone), `pywin32`, `openai` (legacy `<1.0` API), `selenium`, Chrome and ChromeDriver.

## Project structure

```
Automated-Assistant/
├── main.py          # voice loop and command handling
├── maintest.py      # getjob(): runs the AMD job scraper (also prints results when run directly)
├── config.py        # apikey = ""  (OpenAI API key)
└── Testing/
    ├── access.py    # Selenium Job(webdriver.Chrome) class
    └── constants.py # URL and XPath selectors
```

## Prerequisites

- Windows (uses SAPI and `pywin32`).
- A working microphone and internet access.
- An OpenAI API key with access to the legacy completions endpoint.
- Chrome plus a matching ChromeDriver (see below).

## Setup and usage

```bash
pip install SpeechRecognition pyaudio pywin32 "openai<1.0" selenium
```

1. Put your key in `config.py`: `apikey = "sk-..."`. Do not commit it.
2. In `Testing/access.py`, change the `driver_path` default (`E:\AssistedAutomation`) to the folder holding your ChromeDriver. It is appended to `PATH`.
3. Create an `openAI/` folder in the project root (the AI-prompt command writes into it).
4. Run:

```bash
python main.py
```

Then speak, for example "open youtube", "what is the time", or "search jobs".

To test the scraper alone: `python maintest.py`.

## Notes and limitations

- Windows only; the music and Valorant paths in `main.py` are hard-coded to the author's machine, and the "open music" branch does not actually play anything (the call is commented out).
- The scraper depends on absolute XPaths and element IDs of the AMD careers site and will break if the page changes. Only the "amd" company is handled.
- Uses the deprecated `text-davinci-003` model and `openai.Completion` API.
- No license file is included.
