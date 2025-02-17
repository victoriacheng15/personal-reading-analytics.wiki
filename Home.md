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

You can put the app on the Raspberry Pi or your main machine.

- Create the bash script `touch articles_extractor.sh`
- Run `chmod +x articles_extractor.sh`
- Go to the folder, and type `pwd` to get the folder path
- Copy the code below to `articles_extractor.sh`

```bash
#!/bin/bash

cd your_path/articles-extractor

docker compose up

# I save the log in Documents folder
docker logs extractor > log_articles.txt

docker compose down
```
The logging is optional, if you do not want the log file:

```bash
#!/bin/bash

cd your_path/articles-extractor

docker compose up

docker compose down
```

### Cron Schedule

Use [crontab guru](https://crontab.guru/) to find the time you want it to run.

Let's say you would like to run the app at 9 am every day, the cron looks like `0 9 * * *`

- Type `crontab -e`
- If it promotes which editor to use, pick `nano` or your choice
- Scroll down all the way to the bottom
- Type `0 9 * * * your_path/articles_extractor.sh`
- `ctrl + o` -> `enter` -> `ctrl + x`
