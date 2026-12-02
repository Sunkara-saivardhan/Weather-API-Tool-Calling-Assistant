# Weather API Tool-Calling Assistant

A Python CLI that answers weather questions with OpenAI or Groq tool calling and OpenWeatherMap.

## Problem

Give a language model access to current weather data when answering a city-specific question.

## Tech stack

Python, OpenAI SDK, Groq SDK, OpenWeatherMap, python-dotenv

## Features

Select a provider interactively and ask for current conditions, temperatures in Celsius, or humidity.

## Approach

The selected model can request a weather lookup. The CLI executes the tool and passes the weather result back to the model for a natural-language reply.

## Run locally

Clone the repository and create a virtual environment.

```bash
git clone https://github.com/Sunkara-saivardhan/Weather-API-Tool-Calling-Assistant.git
cd Weather-API-Tool-Calling-Assistant
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Use Python 3.10+. Before launching, configure `WEATHER_API` and the selected provider’s `OPENAI_API` or `GROQ_API` in a local `.env` file. Select a provider and try `What is the weather in Tokyo?`. Enter `exit` to quit.

```bash
python main.py
```

## Project structure

`main.py` is the CLI entry point. `providers/` contains the OpenAI and Groq implementations. `tools/weather_api.py` wraps the weather API.

## Screenshot

<!-- Add a screenshot in docs/ or assets/ and link it here. -->

_Terminal transcript showing a weather question and response to be added._
