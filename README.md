# Inquiring-Machine
A machine that inquires.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: What is the result of your inquiry, machine?" \
  | uvx inquiring-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install inquiring-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
inquiring-machine -a multilogue.txt
```
Or:
```bash
inquiring-machine multilogue.txt > response.txt
```
Or:
```bash
inquiring-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import inquiring_machine
```
