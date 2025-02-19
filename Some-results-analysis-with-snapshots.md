![image](https://github.com/user-attachments/assets/f24c8a34-5241-40f4-9b02-9370729c908e)
The fine-tuned model is used to summarize texts. It's a bit questionable though, if the summarizations it creates are very good (at least this example is slightly comical). I actually got better results, when I just used the same model (microsoft's phi-2) as in the LLM course's template from which this code is originally from, although it was not perfect either.

![image](https://github.com/user-attachments/assets/a1ad3e4d-8488-471d-9565-edc2a7110005)

As can be seen from the ROUGE scores, there's some improvement after fine-tuning, when it comes to summarization capabilities, but the model falls short of the target scores:
![image](https://github.com/user-attachments/assets/e7feeb75-c918-434a-b8d3-1586f9d1aa18)
