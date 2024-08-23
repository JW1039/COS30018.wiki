**v0.1:**

First, the virtual environment was configure using python -m venv .venv, to prepare the installation of the requirements.

Then, the requirements specified in stock_prediction.py were read, and typed into requirements.txt. They were then installed using pip install -r requirements.txt:\
![image](https://github.com/user-attachments/assets/7c89fe00-2cff-4803-958c-469b62856057)
![image](https://github.com/user-attachments/assets/f505a86f-eb44-4298-969c-8eeccd05a998)

The program can then be run using py stock_prediction.py, where the model is trained and a chart is displayed:\
![image](https://github.com/user-attachments/assets/53c6c5f4-170a-4b84-881f-a95003acc5d1)


**P1:**

Parameters.py was specified in readme.md. The default parameters lookup data from a sequence number of 50, and a 'step' of 15 days. This default is sufficient.

No dependency version were specified in the original article, which caused errors regarding the "batch_input_shape" argument in the LSTM layer of "stock_prediction.py": 

*ValueError: Unrecognized keyword arguments passed to LSTM: {'batch_input_shape': (None, 50, 5)}*

This is due to versions of tensorflow more recent than 2.15 using keras version 2 instead of version 3, this being the model introducing the LSTM library.\
Setting the tensorflow version to 2.15 removed the error.\
https://keras.io/getting_started/ \
![image](media/keras_version.png)

The model was then able to train for up to 500 epocs. At around 80, the loss was incredibly tiny and negligable, indicating a high accuracy, therefore training was halted.\
![alt text](media/terminal_training_epochs.png)

When run with "test.py", the model proves to very closely predict the price based on the given data.\
![alt text](media/chart_output.png)