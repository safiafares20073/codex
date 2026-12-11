# n8n Weather Update Email Demo

A small n8n practice workflow that retrieves current weather data for Sana’a from the Open-Meteo API and sends an email with the temperature and humidity. It can be run manually or on a daily schedule.

## Workflow

1. Manual Trigger or Schedule Trigger starts the workflow.
2. HTTP Request fetches current weather data from Open-Meteo.
3. Send an Email formats the temperature and humidity into an email.

## Import and configure

1. In n8n, choose **Import from File** and select `Weather_Update_Email_Demo.json`.
2. Open **Send an Email** and enter your own sender and recipient addresses.
3. Create/select your SMTP credential in n8n. Credentials are not included in this export.
4. Execute the workflow manually and confirm the email arrives before enabling the daily schedule.
5. To use the schedule, set the workflow timezone to `Asia/Aden`, then activate the workflow. The host must remain online.

## Notes

- The Open-Meteo endpoint used here does not require an API key.
- This is a small automation practice demo, not a production weather alert service.
- No email password, SMTP secret, or personal email address is included in the repository file.
