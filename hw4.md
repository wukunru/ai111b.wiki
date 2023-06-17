# 請呼叫 openai api 寫一個程式或系統
## 以下來自於ChatGTP
當使用 OpenAI API 創建一個程式或系統時，你可以利用 GPT-3.5 語言模型的能力來執行各種任務，例如自動回答問題、文本生成、翻譯、文章摘要、對話模型等。
以下是一個簡單的例子，使用 OpenAI API 來實現一個對話式問答系統：
```py
import openai

# 設定 OpenAI API 密鑰
openai.api_key = 'YOUR_API_KEY'

def ask_question(question, context):
    # 根據問題和上下文生成一個對話式回答
    response = openai.Completion.create(
        engine='text-davinci-003',
        prompt=f"Q: {question}\nContext: {context}\nA:",
        max_tokens=50,
        temperature=0.7,
        n=1,
        stop=None,
        log_level='info'
    )
    
    # 提取回答內容
    answer = response.choices[0].text.strip()
    
    return answer

# 模擬一些對話上下文
context = "在 2010 年，iPhone 4 推出了。"

# 提出問題並獲取回答
question = "iPhone 4 的特點是什麼？"
answer = ask_question(question, context)
print(f"Q: {question}\nA: {answer}")

question = "哪家公司推出了 iPhone 4？"
answer = ask_question(question, context)
print(f"Q: {question}\nA: {answer}")
```
上述程式碼中，我們使用 openai.Completion.create 函數來向 OpenAI API 提出對話式的問答請求。將問題和上下文作為提示(prompt)傳遞給 API，並指定所需的參數（例如模型引擎、生成的最大令牌數、溫度等）。最後，我們從 API 響應中提取出回答。

當然，這只是 OpenAI API 的一個簡單示例。實際上，你可以運用 GPT-3.5 模型來創建更複雜的系統，包括自動寫作、文本生成、自然語言處理等領域。具體應用取決於你的需求和想像力。記得根據 OpenAI API 的相關文檔和指南來使用 API，以獲得更詳細的信息和最佳實踐。