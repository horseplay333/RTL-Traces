# RTL Traces
This repository is home to the tool mentioned in this paper: https://arxiv.org/pdf/2606.13860. It is a hardware security validation tool that can look at information flow data and create paths from source registers to destination regsiters. 

## How to Use
The code was written and developed in Virtual Studio code and all dependcies are handled internally. Only the ``model`` folder and ``traces.ipynb`` are needed for the tool to function, the ``.pkl`` files serve as examples of possible outcomes and will be generated through the jupyter notebook. 

To run the tool on your local device, first, download the needed files (entire repository works too). The code should automatically be compatible with VS code, you can step through and run each chunk as needed. 

## Outputs
If the code is running as it should here are some sample outputs you should see. 

Code chunk 2 takes the longest to run (between 20 and 40 seconds) but will print update messages as it processes the data. When the chunk is finished you should see this as the output: 

<img width="426" height="109" alt="Screenshot 2026-06-29 at 10 48 45 AM" src="https://github.com/user-attachments/assets/4a5e3938-26ee-4c13-bb6f-31743481f994" />

example output for code chunk 3: 

<img width="459" height="298" alt="Screenshot 2026-06-29 at 10 50 56 AM" src="https://github.com/user-attachments/assets/3bf00ff1-62c7-42b4-a9aa-a6b5514a9224" />

All other chunks should produce data frames of various sizes and formats. Here is another example output from chunk 5. 

<img width="606" height="511" alt="Screenshot 2026-06-29 at 10 52 12 AM" src="https://github.com/user-attachments/assets/a8784362-8f71-4cfd-a944-d0adc13c14a4" />

