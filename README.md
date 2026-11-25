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
```
import os
import openai

from dotenv import load_dotenv, find_dotenv
_ = load_dotenv(find_dotenv())   # Read local .env file
openai.api_key = os.environ['OPENAI_API_KEY']

from langchain.prompts import ChatPromptTemplate
from langchain.chat_models import ChatOpenAI
from langchain.schema.output_parser import StrOutputParser

# Prompt Template
prompt = ChatPromptTemplate.from_template(
    "Explain {topic} in a {level} level with one real-world example."
)

# Model
model = ChatOpenAI()

# Output Parser
output_parser = StrOutputParser()

# LCEL Expression
chain = prompt | model | output_parser

# Execute
response = chain.invoke(
    {
        "topic": "Machine Learning",
        "level": "beginner"
    }
)

print(response)
```

### OUTPUT:

<img width="1871" height="573" alt="image" src="https://github.com/user-attachments/assets/470ad6ca-e509-43f3-82ae-5493b615be29" />


### RESULT:
Thus, the LCEL expression was successfully executed, demonstrating how multiple LangChain components can be chained together to process inputs and generate formatted outputs.
