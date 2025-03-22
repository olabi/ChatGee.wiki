# OPENAI_API 대신 로컬 PC에서 비용 부담 없이 이용하는 방법
[챗지 Release 0.11.1](https://github.com/woensug-choi/ChatGee/releases/tag/v0.11.1), [LM Studio 0.2.16](https://lmstudio.ai/) 버전을 기준으로 작성되었습니다.
- [[ChatGee]](https://woensug-choi.github.io/ChatGee/Introduction.html) 설치 : https://github.com/woensug-choi/ChatGee/releases/tag/v0.11.1
- [[LM Studio]](https://github.com/olabi/ChatGee/wiki/LM-Studio) 설치 : https://lmstudio.ai/
> - LM Studio에서 Gemma, Mistral, Phi, Llama, llava, Solar 등 다양한 모델 검색하여 다운로드 및 사용 가능(단, GPU VRAM 용량에 따라 제한)
> - [[Local Server]](https://raw.githubusercontent.com/olabi/gpt/main/LM_Studio_Local_server.png) : Start Server
![Local Server](https://raw.githubusercontent.com/olabi/gpt/main/LM_Studio_Local_server.png)
- ChatGee-0.11.1/venv_chatgee/lib/python3.10/site-packages/openai/__init__.py 에서 OPENAI_API_BASE 주소 수정

[[OPENAI_API_BASE]](https://raw.githubusercontent.com/olabi/gpt/main/OPENAI_API_BASE.png) : 
api_base = os.environ.get("OPENAI_API_BASE", "https://api.openai.com/v1") 
➡️ api_base = os.environ.get("OPENAI_API_BASE", "http://localhost:1234/v1")
![OPENAI_API_BASE](https://raw.githubusercontent.com/olabi/gpt/main/OPENAI_API_BASE.png)

[[ChatGee]](https://raw.githubusercontent.com/olabi/gpt/main/chatgee.JPG)
![ChatGee](https://raw.githubusercontent.com/olabi/gpt/main/chatgee.JPG)
![lmstudio_mac](https://github.com/olabi/gpt/blob/main/chatgee_mac.png)
---