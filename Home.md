# Welcome to the articles-extractor wiki!

The app is currently capable of extracting articles from:
- freeCodeCamp
- Substack
- The GitHub Blog

I may expand support to include additional sites.

## Getting started

### Installation

```bash
git clone git@github.com:victoriacheng15/articles-extractor.git

cd articles-extractor
```

### Set up Google APIs

Check out the guide from [Python quickstart by Google](https://developers.google.com/sheets/api/quickstart/python)

### `credentials.json` Setup  

1. **Download credentials**: After enabling the Google Sheets API, download your credentials JSON file from Google Cloud Console.  
2. **Rename and place**:  
   - Rename the file to `credentials.json`.  
   - Move it to the project’s **root directory**.  
3. **Custom filename?**:  
   - If you use a different name, update:  
     - The `get_creds()` function in `utils/sheet.py` to reference your filename.  
     - The `.gitignore` entry to exclude your custom-named file.   

```py
# utils/sheet.py
def get_creds():
    return os.path.join(os.path.dirname(__file__), "..", "credentials.json") # update the file name
```

```
# .gitignore
# first line
credentials.json # update the file name
```

> ⚠️ **Never commit credentials**: Ensure your `.gitignore` file includes `credentials.json` (or your custom name) to avoid exposing secrets. 

### Add Providers to Google Sheet

1. **Create a worksheet**:  
   - Name the sheet `providers` (exact spelling, lowercase).

2. **Build your provider list**:  
   Create a table with these columns:  
   | `name`       | `element` (CSS selector/class) | `url`                          |
   |--------------|-------------------------------|--------------------------------|
   | freecodecamp | article                       | https://www.freecodecamp.org/news/ |
   | github       | article                       | https://github.blog/category/engineering/ |
   | substack     | pencraft pc-display-flex pc-flexDirection-column pc-gap-4      | https://[your-substack].substack.com/archive |
   | substack     | pencraft pc-display-flex pc-flexDirection-column pc-gap-4      | https://[your-substack].substack.com/archive |
   | substack     | pencraft pc-display-flex pc-flexDirection-column pc-gap-4      | https://[your-substack].substack.com/archive |

   **Notes**:  
   - Replace `[your-substack]` with your actual Substack domain.

## Deployment

Choose **one** of these methods to run the scraper:

---

### 1. Manual Local Run
```bash
# Create and activate virtual environment (recommended)
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# Install dependencies and run
pip install -r requirements.txt
python3 main.py

# Alternative using Makefile
make init
make run
```

---

### 2. Docker + Cron Scheduling
1. **Run with Docker**:
   ```bash
   make up  # Builds and starts container
   ```

2. **Schedule with cron**:
   ```bash
   crontab -e
   ```
   Add line for your schedule (example: daily at 9 AM):
   ```bash
   0 9 * * * cd ~/path_to_project/articles-extractor && make up  
   ```
   Use [crontab.guru](https://crontab.guru/) to customize timing.

> Replace `~/path_to_project` with your project’s **absolute path** (use `pwd` in the terminal to confirm).  

---

### 3. GitHub Actions
1. **Add secrets** in repo settings (`Settings > Secrets and variables > Actions`):
   - `CREDENTIALS`: Paste **entire content** of your `credentials.json`
   - `SHEET_ID`: Your Google Sheet ID

2. **Example workflow** (already configured if using repo's `.github/workflows/`):
   ```yaml
   on:
     schedule:
       - cron: '0 9 * * *'  # Daily at 9 AM UTC
     workflow_dispatch:     # Manual trigger
   ```
   The action will automatically:
   - Install dependencies
   - Run `main.py`
   - Clean up resources

---

**Note**: For Docker/GitHub deployments, ensure your `.env` matches your environment variables.