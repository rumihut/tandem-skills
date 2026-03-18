# Data Extraction Skill

Extract structured data from any website using Tandem browser automation.

## Overview

This skill enables autonomous data extraction from websites that don't have APIs or where APIs are limited/expensive. Perfect for lead generation, price monitoring, research, and competitive intelligence.

## Capabilities

- Navigate to any URL
- Extract text, links, tables, images
- Handle pagination automatically
- Export data to JSON or CSV
- Schedule recurring extractions
- Handle dynamic content (JavaScript-rendered)

## Use Cases

1. **Lead Generation**
   - Extract contact info from LinkedIn profiles
   - Scrape business listings from directories
   - Gather prospect data from Crunchbase

2. **Price Monitoring**
   - Track competitor pricing
   - Monitor inventory levels
   - Alert on price changes

3. **Research**
   - Collect data from academic sources
   - Aggregate news articles
   - Build datasets from public records

4. **Content Aggregation**
   - Gather job postings
   - Collect real estate listings
   - Compile event information

## Configuration

### Required

- `TANDEM_API_TOKEN` - Path to token file (default: ~/.tandem/api-token)
- `EXTRACTION_URL` - Target website URL
- `OUTPUT_PATH` - Where to save extracted data

### Optional

- `SELECTORS` - CSS selectors for specific elements (default: auto-detect)
- `PAGINATION_SELECTOR` - Next page button/link selector
- `MAX_PAGES` - Limit pagination (default: 1)
- `DELAY` - Seconds between requests (default: 2)
- `FORMAT` - Output format: json or csv (default: json)

## Usage

### Basic Extraction

```yaml
# In your OpenClaw config or task
skill: data-extraction
config:
  url: "https://example.com/directory"
  output: "./data/extracted.json"
```

### With Pagination

```yaml
skill: data-extraction
config:
  url: "https://example.com/listings?page=1"
  output: "./data/listings.csv"
  format: csv
  pagination:
    selector: "a.next-page"
    max_pages: 10
  delay: 3
```

### Extract Specific Elements

```yaml
skill: data-extraction
config:
  url: "https://linkedin.com/in/profile"
  output: "./data/profile.json"
  selectors:
    name: "h1.top-card-layout__title"
    headline: ".top-card-layout__headline"
    company: ".experience-item__company-name"
```

## Implementation

### Step 1: Initialize Tandem

```javascript
const TANDEM_URL = "http://127.0.0.1:8765";
const TOKEN = await readFile("~/.tandem/api-token", "utf8");

const headers = {
  "Authorization": `Bearer ${TOKEN.trim()}`
};
```

### Step 2: Navigate to Target

```javascript
// Open new tab
await fetch(`${TANDEM_URL}/tabs/open`, {
  method: "POST",
  headers,
  body: JSON.stringify({
    url: EXTRACTION_URL,
    focus: true
  })
});

// Wait for page load
await sleep(3000);
```

### Step 3: Extract Data

```javascript
// Use execute-js for complex extraction
const extractData = async () => {
  const jsCode = `
    const items = [...document.querySelectorAll('.listing-item')].map(el => ({
      title: el.querySelector('.title')?.innerText?.trim(),
      link: el.querySelector('a')?.href,
      description: el.querySelector('.desc')?.innerText?.trim(),
      price: el.querySelector('.price')?.innerText?.trim()
    }));
    JSON.stringify(items);
  `;
  
  const response = await fetch(`${TANDEM_URL}/execute-js`, {
    method: "POST",
    headers: { ...headers, "Content-Type": "application/json" },
    body: JSON.stringify({ code: jsCode })
  });
  
  const result = await response.json();
  return JSON.parse(result.result);
};
```

### Step 4: Handle Pagination

```javascript
const hasNextPage = async (selector) => {
  const jsCode = `
    const nextBtn = document.querySelector('${selector}');
    nextBtn ? nextBtn.href || true : false;
  `;
  
  const response = await fetch(`${TANDEM_URL}/execute-js`, {
    method: "POST",
    headers,
    body: JSON.stringify({ code: jsCode })
  });
  
  return (await response.json()).result;
};

const clickNextPage = async (ref) => {
  await fetch(`${TANDEM_URL}/snapshot/click`, {
    method: "POST",
    headers,
    body: JSON.stringify({ ref })
  });
  await sleep(2000);
};
```

### Step 5: Export Data

```javascript
const exportData = async (data, format, path) => {
  if (format === "csv") {
    const csv = convertToCSV(data);
    await writeFile(path, csv);
  } else {
    await writeFile(path, JSON.stringify(data, null, 2));
  }
};
```

## Example: LinkedIn Profile Extraction

```javascript
const extractLinkedInProfile = async (profileUrl) => {
  // Navigate
  await navigate(profileUrl);
  
  // Extract using accessibility tree
  const snapshot = await getSnapshot();
  
  const data = {
    name: findByLabel(snapshot, "Name"),
    headline: findByLabel(snapshot, "Headline"),
    company: findByLabel(snapshot, "Company"),
    location: findByLabel(snapshot, "Location"),
    connections: findByLabel(snapshot, "Connections"),
    about: findByLabel(snapshot, "About")
  };
  
  // Scroll to get experience
  await scrollPage(500);
  const experience = await extractExperience();
  
  return { ...data, experience };
};
```

## Safety & Ethics

### Rate Limiting
- Always include delays between requests
- Respect robots.txt
- Monitor for 429/403 responses

### Privacy
- Only extract publicly available data
- Don't circumvent login walls
- Respect terms of service

### Legal Considerations
- Check website ToS before scraping
- Don't scrape personal data (GDPR/CCPA)
- Use for legitimate business purposes only

## Troubleshooting

### Page Won't Load
- Check URL is accessible
- Verify Tandem is running
- Try longer delay for JavaScript-heavy sites

### No Data Extracted
- Verify selectors match page structure
- Check if content is dynamically loaded
- Use browser dev tools to inspect elements

### Blocked by Anti-Bot
- Increase delay between requests
- Rotate user agents (Tandem handles this)
- Consider using residential proxies

## Related Skills

- **form-filling** - Complementary: fill forms with extracted data
- **social-media** - Use extracted data for outreach
- **monitoring** - Schedule recurring extractions

## Version History

- v1.0.0 - Initial release
  - Basic extraction with selectors
  - Pagination support
  - JSON/CSV export

## Credits

Built for the OpenClaw ecosystem using Tandem browser automation.
