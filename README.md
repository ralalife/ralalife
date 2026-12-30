# SoYoung Jang · 장소영

**Software developer · Business owner · Licensed real estate agent in Korea**

[한국어](./README.ko.md) · [Dusty Draft on GitHub](https://github.com/dusty-agent) · [LinkedIn](https://www.linkedin.com/in/thebestsoyoung/) · [Email](mailto:theplaceyoung@gmail.com)

I build software for the businesses I run. At [Dusty Draft](https://dustydraft.com/), I turn Korean real estate news and public notices into video briefings. At [Exotic Ordinary](https://exoticordinary.com/), I build tools that help people design jewelry and find music for a space.

I studied electrical and electronic engineering at Yonsei University. I’ve designed enterprise storage systems, developed statistical process control software and explored machine learning applications for manufacturing. In 2019, I [started Exotic Ordinary](https://dustydraft.com/company).

## Selected work · 2026

### [AssetPicker](https://github.com/dusty-agent/assetpicker) · Real estate reporting

**Do two notices with the same title describe the same project?** A title like “Housing Construction Plan Approval” tells you very little about the site. For Development Update, I built a [notice filter](https://github.com/dusty-agent/assetpicker/blob/main/app/development/selector.py) that checks the source, notice number and title, then compares similar events using project names and locations when available.

- **[AP Daily](https://github.com/dusty-agent/assetpicker/tree/main/app/daily)** turns RSS articles into narrated news videos. My [caption uploader](https://github.com/dusty-agent/assetpicker/blob/main/app/youtube/captions.py) recognizes SRT files in 19 languages and skips tracks already on YouTube.
- **[Market Reader](https://github.com/dusty-agent/market-reader-mvp)** turns exchange rates and lending rates into short videos. To handle weekends and holidays, the [collector](https://github.com/dusty-agent/market-reader-mvp/blob/main/collectors.py) compares the two most recent dates with published exchange rates.

[Watch AssetPicker on YouTube](https://www.youtube.com/@assetpicker)

### [Exotic Ordinary](https://exoticordinary.com/studio) · Bespoke Jewelry Studio

A ring needs a band style and size. A necklace needs a chain style and length. I built a [design form](https://github.com/dusty-agent/exotic/blob/main/app/studio/page.tsx) that changes with the piece and turns the customer's choices into an order sheet they can review before contacting the studio.

I filed a Korean patent application for computer-assisted jewelry design in October 2024. It was published in May 2026 as [KR20260064202A](https://patents.google.com/patent/KR20260064202A/ko).

### [Exotic Lounge](https://exoticordinary.com/lounge) · Atmosphere Finder

I built a [music finder](https://github.com/dusty-agent/exotic/blob/main/public/lounge-finder/index.html) for listeners who start with a scene in mind. Choose a café at sunset, then add weather, mood or genre. When nothing matches every selected filter, the finder ranks alternatives by how many conditions they meet.

## Tools in practice

<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" width="27" height="27"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/fastapi/fastapi-original.svg" alt="FastAPI" width="27" height="27"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/playwright/playwright-original.svg" alt="Playwright" width="27" height="27"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="TypeScript" width="27" height="27"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nextjs/nextjs-original.svg" alt="Next.js" width="27" height="27"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/flutter/flutter-original.svg" alt="Flutter" width="27" height="27"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/dart/dart-original.svg" alt="Dart" width="27" height="27"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/spring/spring-original.svg" alt="Spring" width="27" height="27">

| Area | Tools and examples |
| --- | --- |
| Data and APIs | Python, FastAPI · [Parcel history API with synthetic data](https://github.com/dusty-agent/asset-provenance-api) |
| Media automation | OpenAI Responses API, text-to-speech, Playwright, FFmpeg, YouTube Data API |
| Web and app interfaces | TypeScript, Next.js, JavaScript, Flutter, Dart · [Korean and English localization](https://github.com/theplaceyoung/draft-home/tree/main/lib) |
| Manufacturing | Spring Framework, manufacturing execution systems (MES), statistical process control (SPC) |

I'm interested in computer vision for manufacturing, public records and real estate data. [Get in touch](mailto:theplaceyoung@gmail.com) if you're working on a similar problem.
