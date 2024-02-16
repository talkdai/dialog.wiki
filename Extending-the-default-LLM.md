This project uses as a base LLM implementation the class ChatOpenAI from Langchain. If you want to extend the default LLM, you can create a new class that inherits from AbstractLLM (located in the file src/llm/abstract_llm.py) and override the methods you want to change and add behavior.

To use your custom LLM, just add the environment variable LLM_CLASS to your .env file/environment variables:

```
LLM_CLASS=plugins.my_llm.MyLLMClass
```

If you don't implement your own LLM model or your model doesn't inherit the class from AbstractLLM, the default LLM will be used by default.

