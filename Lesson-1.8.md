```
🏗️ Work in Progress...
```

This lesson will teach you the following:

- Airtable
- Data Fetching

## Instructions

### Setup Airtable

1. Sign up (or login) for an Airtable account: https://airtable.com/signup
2. Create a new base
3. Choose a Title, Icon, and Color for your base
4. Rename "Table 1" to "Default"
5. Within the table, rename the first column to "Title" and delete the other columns
6. Add one or more todo items to the table

### Create Environment File

1. Open code editor
2. Create a new file named `.env.local` in the root directory

> `dotenv` files use the syntax `VARIABLE=value` ([See official rules](https://www.npmjs.com/package/dotenv#rules))

### Generate Airtable API Key

1. Navigate to https://airtable.com/account
2. Click "Generate API Key"
3. Copy the key from the input field
4. Open `.env.local`
5. Create a new variable named `REACT_APP_AIRTABLE_API_KEY`
4. Paste the key as its value

### Connect to Airtable API

1. Click "Help" button
2. Click "API Documentation" link
3. Copy the "Base ID"
4. Open `.env.local`
5. Create a new variable named `REACT_APP_AIRTABLE_BASE_ID`
6. Paste the ID as its value

### Fetch Data from Airtable

Coming soon...

### Write Data to Airtable

Coming soon...