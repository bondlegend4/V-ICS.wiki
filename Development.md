To set up a Python virtual environment in a folder called `openplc` and name it `test_env`, follow these steps:

1. **Navigate to the `openplc` folder:**
   Open your terminal or command prompt and navigate to the directory where you want to create the `openplc` folder.

   ```bash
   mkdir openplc
   cd openplc
   ```

2. **Create the virtual environment:**
   Use Python’s `venv` module to create a virtual environment named `test_env`.

   ```bash
   python -m venv test_env
   ```

3. **Activate the virtual environment:**

   - **On Windows:**

     ```bash
     test_env\Scripts\activate
     ```

   - **On macOS/Linux:**

     ```bash
     source test_env/bin/activate
     ```

4. **Verify that the environment is active:**
   You can check if the virtual environment is activated by running:

   ```bash
   which python  # macOS/Linux
   where python  # Windows
   ```

   The output should point to the `test_env` directory.

Now you have successfully set up and activated a Python environment called `test_env` inside the `openplc` folder. You can install packages and develop your project within this isolated environment.