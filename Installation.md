1. Firstly clone the Repo and change directory to the BrushStrokes folder.

```bash
git clone https://github.com/ReddyKousic/BrushStrokes.git && cd BrushStrokes
```
2. Create a Python Virtual Environment for this project and activate it. (Open in VS Code)

```bash
python -m venv BrushStrokesENV
./BrushStrokesENV/Scripts/activate
```

3. Next install the requirements.
```bash
pip install -r requirements.txt
```
   Optional : Create an account in Supabase, create a new project and finally create a Storage bucket called `testbucket`.
   And create a new file called `.env` in the root of the project as below.

   ```bash
   SUPABASE_URL= <YOUR_SUPABASE_URL>
   API_KEY= <YOUR-SERVICE_ROLE_API_KEY>
   ```
4. Start the server. (In Debug mode by default)
```bash
python main.py
```

> [!TIP]
> Consider opening a new issue if you face any problem during installation.

