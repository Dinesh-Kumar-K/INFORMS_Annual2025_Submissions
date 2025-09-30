```markdown
# INFORMS Annual 2025 Conference Data Scraper

This notebook outlines the process of scraping data from the INFORMS Annual 2025 conference website, specifically focusing on retrieving event details and associated auditor/presentation information.

## 1. Importing Libraries

First, we import all the necessary libraries for web scraping, data manipulation, and concurrent processing.

```python
import requests
from bs4 import BeautifulSoup

from concurrent.futures import ThreadPoolExecutor
import time
from tqdm import tqdm
import pandas as pd
import random
```

## 2. Fetching Event List

We start by fetching the initial list of events from the `EventsAAG.aspx` page. This involves setting up cookies and headers that mimic a browser request to ensure successful retrieval.

```python
import requests

cookies = {
    'VisitedDefault': 'TRUE',
    'ASP.NET_SessionId': 'e0gdzjr2ophqnivf1pb3k3nx',
    'SubmissionData': 'sbmID=-999',
}

headers = {
    'accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7',
    'accept-language': 'en-US,en;q=0.9',
    'priority': 'u=0, i',
    'sec-ch-ua': '"Chromium";v="140", "Not=A?Brand";v="24", "Google Chrome";v="140"',
    'sec-ch-ua-mobile': '?0',
    'sec-ch-ua-platform': '"Windows"',
    'sec-fetch-dest': 'document',
    'sec-fetch-mode': 'navigate',
    'sec-fetch-site': 'none',
    'sec-fetch-user': '?1',
    'upgrade-insecure-requests': '1',
    'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/140.0.0.0 Safari/537.36',
}

response = requests.get(
    'https://submissions.mirasmart.com/InformsAnnual2025/Itinerary/EventsAAG.aspx',
    cookies=cookies,
    headers=headers,
)
```

## 3. Parsing Event Links

The HTML content is then parsed using `BeautifulSoup` to extract event titles and their corresponding URLs.

```python
soup = BeautifulSoup(response.text, 'html.parser')
table_result = [(i.text, i['href']) for i in soup.find_all('a') if 'EventDetail' in str(i)]
```

## 4. Creating Event DataFrame

The extracted event data is organized into a Pandas DataFrame. New columns for 'ID' and a full 'URL' are generated based on the existing 'url'.

```python
table_result_df = pd.DataFrame(list(table_result), columns=['title', 'url'])
table_result_df['ID'] = table_result_df['url'].apply(lambda x: x.split('=')[-1])
table_result_df['URL'] = 'https://submissions.mirasmart.com/InformsAnnual2025/Itinerary/EventDetail.aspx?evt=' + table_result_df['ID']
```

## 5. Fetching Presentation Details

For each event, we fetch the details of associated presentations. This is done efficiently using `ThreadPoolExecutor` for concurrent requests. A function `get_event_detail` is defined to handle the fetching and parsing of presentation URLs for a given event ID.

```python
import requests

cookies = {
    'VisitedDefault': 'TRUE',
    'ASP.NET_SessionId': 'e0gdzjr2ophqnivf1pb3k3nx',
    'SubmissionData': 'sbmID=-999',
}

headers = {
    'accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7',
    'accept-language': 'en-US,en;q=0.9',
    'priority': 'u=0, i',
    'referer': 'https://submissions.mirasmart.com/InformsAnnual2025/Itinerary/EventsAAG.aspx',
    'sec-ch-ua': '"Chromium";v="140", "Not=A?Brand";v="24", "Google Chrome";v="140"',
    'sec-ch-ua-mobile': '?0',
    'sec-ch-ua-platform': '"Windows"',
    'sec-fetch-dest': 'document',
    'sec-fetch-mode': 'navigate',
    'sec-fetch-site': 'same-origin',
    'sec-fetch-user': '?1',
    'upgrade-insecure-requests': '1',
    'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/140.0.0.0 Safari/537.36',
}

def get_event_detail(ID):
    """
    Fetches presentation URLs for a given event ID.
    """
    params = {
        'evt': ID,
    }

    response = requests.get(
        'https://submissions.mirasmart.com/InformsAnnual2025/Itinerary/EventDetail.aspx',
        params=params,
        cookies=cookies,
        headers=headers,
    )

    soup = BeautifulSoup(response.text, 'html.parser')
    lis_pres = soup.find_all('div', class_='PresentationBox PresentationBoxFlow')
    urls = [i.find('a')['href'] for i in lis_pres]
    return urls, ID

# Execute the fetching of presentation details concurrently
with ThreadPoolExecutor(max_workers=4) as executor:
    results = list(tqdm(executor.map(get_event_detail, table_result_df['ID'].values), total=len(table_result_df['ID'].values)))

results_df = pd.DataFrame(results, columns=['urls', 'ID'])
results_df = results_df.explode(['urls'])

# Merge presentation details back with the main event DataFrame
merged_df1 = table_result_df.merge(results_df, on='ID', how='left')
merged_df1['AuditorsPageID'] = merged_df1['urls'].apply(lambda x: x.split('=')[-1] if isinstance(x, str) and 'PresentationDetail' in x else None)
```

## 6. Fetching Auditor and Description Details

The `GetAudiorName` function is designed to fetch the names, locations, titles, and descriptions from the `PresentationDetail.aspx` page, using the `AuditorsPageID`. A helper function `clean_text_fromhtml` is used to extract clean text from HTML.

```python
import requests

cookies = {
    'VisitedDefault': 'TRUE',
    'ASP.NET_SessionId': 'e0gdzjr2ophqnivf1pb3k3nx',
    'SubmissionData': 'sbmID=-999',
}

headers = {
    'accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7',
    'accept-language': 'en-US,en;q=0.9',
    'cache-control': 'max-age=0',
    'priority': 'u=0, i',
    'referer': 'https://submissions.mirasmart.com/InformsAnnual2025/Itinerary/EventDetail.aspx?evt=1255',
    'sec-ch-ua': '"Chromium";v="140", "Not=A?Brand";v="24", "Google Chrome";v="140"',
    'sec-ch-ua-mobile': '?0',
    'sec-ch-ua-platform': '"Windows"',
    'sec-fetch-dest': 'document',
    'sec-fetch-mode': 'navigate',
    'sec-fetch-site': 'same-origin',
    'sec-fetch-user': '?1',
    'upgrade-insecure-requests': '1',
    'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/140.0.0.0 Safari/537.36',
}

def clean_text_fromhtml(html):
    """Cleans HTML by parsing it and extracting text, with specific splitting logic."""
    clean_text = BeautifulSoup(html, "lxml").text
    try:
        return clean_text.split('\t\t\t\t')[1]
    except:
        return clean_text

def GetAudiorName(ID):
    """
    Fetches auditor names, locations, titles, and descriptions for a given presentation ID.
    """
    try:
        params = {
            'evdid': ID,
        }

        response = requests.get(
            'https://submissions.mirasmart.com/InformsAnnual2025/Itinerary/PresentationDetail.aspx',
            params=params,
            cookies=cookies,
            headers=headers,
        )
        soup = BeautifulSoup(response.text, 'lxml')

        title = soup.find('h3').text.strip()

        try:
            # Extracting descriptions, handling potential errors
            descriptions_html_section = str(soup).split('ctl00_BodyContent_divAuthorSection')[1].split('ctl00_BodyContent_divFileLinks')[0]
            descriptions = clean_text_fromhtml(descriptions_html_section).replace('Print Abstract', '').strip()
        except Exception as e:
            print(f"Error extracting descriptions for ID {ID}: {e}")
            descriptions = None

        # Extracting author names and locations
        name_loca_elements = soup.find('div', id='ctl00_BodyContent_divAuthorSection').text.split(';')
        name_loca_list = []
        for item in name_loca_elements:
            parts = item.split(',')
            if len(parts) >= 2:
                name = parts[0].strip()
                location = ','.join(parts[1:]).strip()
                name_loca_list.append({'name': name, 'location': location, 'ID': ID, 'title': title, 'descriptions': descriptions})
            elif item.strip(): # Handle cases with only a name or no clear comma separation
                 name_loca_list.append({'name': item.strip(), 'location': None, 'ID': ID, 'title': title, 'descriptions': descriptions})

        if not name_loca_list: # If no authors were found through the split logic
             return [{'name': None, 'location': None, 'ID': ID, 'title': None, "descriptions": None}]

        return name_loca_list

    except Exception as e:
        print(f"Error processing ID {ID}: {e}")
        return [{'name': None, 'location': None, 'ID': ID, 'title': None, "descriptions": None}]


# Execute the fetching of auditor details concurrently
with ThreadPoolExecutor(max_workers=4) as executor:
    AudiorName_result = list(tqdm(executor.map(GetAudiorName, merged_df1['AuditorsPageID'].values), total=len(merged_df1['AuditorsPageID'].values)))

# Flatten the results and create a DataFrame
AudiorName_result_flat = [j for i in AudiorName_result for j in i]
AudiorName_result_flat_df = pd.DataFrame(AudiorName_result_flat)
AudiorName_result_flat_df.rename(columns={'ID': 'AuditorsPageID'}, inplace=True)

# Clean up null AuditorsPageID entries
AudiorName_result_flat_df = AudiorName_result_flat_df[AudiorName_result_flat_df['AuditorsPageID'].notna()]

# Merge auditor details with the main DataFrame
merge_3 = merged_df1.merge(AudiorName_result_flat_df, on='AuditorsPageID', how='left')
```

## 7. Data Cleaning and Structuring

The fetched data is then cleaned. This includes removing extra whitespace, handling missing values, and renaming columns for better readability. Regular expressions are used to further clean up string data.

```python
# Renaming columns for clarity
merge_3.columns = ['EventTitle', 'Event_URL', 'EventID', 'EventURL', 'AuditorsPageURL', 'AuditorsPageID', 'AuditorsName',
       'AuditorsLocation', 'AuditorsPageTitle', 'Descriptions']

# Reordering columns
merge_3 = merge_3[['EventID', 'EventTitle', 'Event_URL',
 'AuditorsPageID', 'AuditorsPageTitle', 'AuditorsPageURL',
 'AuditorsName', 'AuditorsLocation', "Descriptions"]]

# Applying regex to clean string data
import re
merge_3 = merge_3.apply(lambda x: re.sub(r'\n+', '', x).strip() if isinstance(x, str) else x)

# Stripping whitespace from specific columns
merge_3['EventTitle'] = merge_3['EventTitle'].apply(lambda x: x.strip() if isinstance(x, str) else x)
merge_3['AuditorsName'] = merge_3['AuditorsName'].apply(lambda x: x.strip() if isinstance(x, str) else x)
merge_3['AuditorsLocation'] = merge_3['AuditorsLocation'].apply(lambda x: x.strip() if isinstance(x, str) else x)
merge_3['AuditorsPageTitle'] = merge_3['AuditorsPageTitle'].apply(lambda x: x.strip() if isinstance(x, str) else x)
merge_3['Descriptions'] = merge_3['Descriptions'].apply(lambda x: x.strip() if isinstance(x, str) else x)

# Further cleaning of descriptions by removing specific HTML fragments
merge_3['Descriptions'] = merge_3['Descriptions'].apply(lambda x: x.split(';">\n')[1] if isinstance(x, str) and ';">\n' in x and len(x.split(';">\n')) > 1 else x)
```

## 8. Merging with External Data

Finally, the scraped data is merged with an external Excel file (`mapp_df`) based on matching titles, allowing for enrichment with pre-existing information.

```python
# Load external data (replace with your actual file path)
mapp_df = pd.read_excel('/content/INFORMS 2025_Automate File(Description).xlsx')

# Merge the scraped data with the external DataFrame
marge_df = pd.merge(mapp_df, merge_3, left_on='Title', right_on='AuditorsPageTitle', how='left')
```

The resulting `marge_df` contains the combined information from the website scraping and the external Excel file.

*(Note: The commented-out line below indicates an optional step to save the final merged DataFrame to an Excel file.)*
```python
# merge_3.to_excel('/content/drive/MyDrive/Company Project/INFORMS_Annual2025_Submissions/data/INFORMS2025_ConferenceEvents_Auditors_Details_ScrapedData_2025-09-17.xlsx')
```
```