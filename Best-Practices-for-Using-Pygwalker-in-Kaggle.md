> Pygwalker>=0.3.17

In the Kaggle notebook, it is quite painful to have two different sessions reading and writing to the same file.

In the past, users import Pygwalker to generate their charts in Kaggle. When users saved their notebooks, they found that their charts disappeared. This is because Pygwalker requires a file to save the user's chart configurations, and performing this operation smoothly in Kaggle is not possible.

Below, three methods are introduced to save Pygwalker charts in a Kaggle notebook.


***


## Use Kanaries Cloud File(Highly Recommended)

**Demo Code**

```python
walker = pyg.walk(df, spec="ksf://<your_workspace_name>/<your_file_name>")
```

**Click Save Icon To Save Your Conifg**

![image](https://github.com/Kanaries/pygwalker/assets/28337703/27b1ec8f-673b-4558-9fcd-c5233d93fb40)

Click the save icon to save your chart configurations. If the save is successful, all the charts you created using Pygwalker will be displayed when you save the notebook.

**How To Get Kanaries Api Key**

refer it: [How to get api key of kanaries?](https://github.com/Kanaries/pygwalker/wiki/How-to-get-api-key-of-kanaries%3F)

**How To Set Kanaries Api Key In Kaggle**

![isvCEgh3PZ](https://github.com/Kanaries/pygwalker/assets/28337703/b4111d58-da5d-4921-858e-5a1eac0cb0ad)

![img_v3_025l_0a0b71ad-807c-42de-9447-0f23b074302g](https://github.com/Kanaries/pygwalker/assets/28337703/1758798a-e220-4071-ab9b-a327c6e7bb71)


***


## Use Export Code Tool In Pygwalker

**1. Click Export Code Icon**

![image](https://github.com/Kanaries/pygwalker/assets/28337703/d294dbb0-5cd0-44e3-94ea-f3d3d542155e)

**2. Copy Code**

![image](https://github.com/Kanaries/pygwalker/assets/28337703/a6f3e11a-e580-4d77-b0f4-0a4f1317c218)

**3. Paste the code, run it, and then you can save your notebook.**



## Use Quick Save In Kaggle

![Fx6ffUoDGB](https://github.com/Kanaries/pygwalker/assets/28337703/cf9369e4-37fb-4345-8aa3-b9fddd17350f)



