<img src="media/header.svg" alt="Exortik — Computer Vision, Robotics, LLM Agents" width="100%">

<!-- No repository links yet: these projects aren't published, and every link
     would 404. Add them once the repos are up. -->

## Projects

**SCARA arm that follows a human arm.**
An overhead camera watches a person; the arm follows with its shoulder and elbow.
The C30 drive only exposes speed over Modbus, so the position loop is closed in
software on top of the speed mode. Three drives share one RS-485 bus, polled
round-robin, six frames per sweep. Joint angles come from the directions between
points rather than from the points themselves, so it doesn't matter where in frame
the person stands. Offline voice commands: 11 out of 11 recognised.
*Python, MediaPipe, pymodbus, RealSense, vosk*

**MineAI.**
Minecraft agents that set their own goals: they perceive the world, plan through an
LLM, act through code and remember what happened. A testbed for the parts that look
easy in papers and aren't — spatial understanding, real-time reaction, memory.
*Python, LLM, agent systems*

**Litter detection for a street-cleaning robot.**
Training YOLO to spot litter on the street, so a cleaning robot knows what to pick
up and what to leave alone.
*Python, YOLO, computer vision*

**Botalka.**
An exam-prep trainer for school maths: short quizzes, real-time 1v1 duels, ratings
and leagues.
*Python, FastAPI, PostgreSQL, Docker*

**Telegram bots.**
A multi-user assistant and a personal bot on the Claude API — keeps context, tracks
tasks, messages first when there's a reason to.
*Python, aiogram, Claude API, PostgreSQL*

**Hardware.**
A six-axis arm with an Intel RealSense, arm control through an ESP32, gesture
control for a MeArm.
*Python, C++, Arduino, ESP32*

## Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white)

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

## Contact

<!-- Fill these in, delete what you don't need. -->

[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/YOUR_HANDLE)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:YOUR_EMAIL)
