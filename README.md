## Design and Implementation of LangChain Expression Language (LCEL) Expressions

### AIM:
To design and implement a LangChain Expression Language (LCEL) expression that utilizes at least two prompt parameters and three key components (prompt, model, and output parser), and to evaluate its functionality by analyzing relevant examples of its application in real-world scenarios.

### PROBLEM STATEMENT:
Develop an LCEL application that accepts two input parameters through a prompt template, processes the request using the ChatOpenAI language model, and formats the output using the StrOutputParser. The application should demonstrate the chaining of LangChain components using the LCEL (|) operator.

### DESIGN STEPS:

#### STEP 1:
Import the required LangChain libraries, load the OpenAI API key, and initialize the Prompt Template with two input parameters.

#### STEP 2:
Initialize the ChatOpenAI model and the StrOutputParser to generate and format the response.

#### STEP 3:
Create the LCEL chain using the pipe (|) operator, invoke the chain with sample inputs, and display the generated output.

### PROGRAM:

# Name : Rougith D
# Register number : 212225220087

```python
import os
import openai

from dotenv import load_dotenv, find_dotenv
_ = load_dotenv(find_dotenv())
openai.api_key = os.environ["OPENAI_API_KEY"]
```
```python
!pip install pydantic==1.10.8
```
```python
from langchain.prompts import ChatPromptTemplate
from langchain.chat_models import ChatOpenAI
from langchain.schema.output_parser import StrOutputParser
```

#### Simple chain

```python
prompt = ChatPromptTemplate.from_template(
    "Give three interesting facts about {topic}."
)
```
```python
model = ChatOpenAI()
output_parser = StrOutputParser()
```
```python
chain = prompt | model | output_parser
```
```python
chain.invoke({"topic":"Artificial Intelligence"})
```

#### Complec chain

```python
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import DocArrayInMemorySearch
```
```python
vectorstore = DocArrayInMemorySearch.from_texts(
    [
        "TechNova Solutions is headquartered in Bengaluru.",
        "TechNova Solutions develops AI-powered business software."
    ],
    embedding=OpenAIEmbeddings()
)

retriever = vectorstore.as_retriever()
```
```python
template = """
Answer the question based only on the following context.

{context}

Question: {question}
"""

prompt = ChatPromptTemplate.from_template(template)
```
```python
from langchain.schema.runnable import RunnableMap
```
```python
chain = RunnableMap({
    "context": lambda x: retriever.get_relevant_documents(x["question"]),
    "question": lambda x: x["question"]
}) | prompt | model | output_parser
```
```python
chain.invoke({"question":"Where is TechNova Solutions headquartered?"})
```

### OUTPUT:

#### Simple chain
<img width="1411" height="70" alt="image" src="https://github.com/user-attachments/assets/45166571-56cf-412a-8f69-cec37c232f62" />

#### Complex chain
<img width="544" height="29" alt="image" src="https://github.com/user-attachments/assets/c95d13ea-1e41-4511-bf36-910dde903101" />



### OUTPUT:

<img width="1871" height="573" alt="image" src="https://github.com/user-attachments/assets/470ad6ca-e509-43f3-82ae-5493b615be29" />


### RESULT:
Thus, the LCEL expression was successfully executed, demonstrating how multiple LangChain components can be chained together to process inputs and generate formatted outputs.
