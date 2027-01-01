# Hours Back, Episode 1: the Monday sales report in n8n

Three exports in (online orders, cafe POS, wholesale invoices), one five-line email out, every Monday at 7am.

## Use it
1. In n8n: Workflows > Import from file > hours-back-01-monday-report.n8n.json
2. Put the three CSV files from sample-data/ in the folder named in the "Report settings" node (default /home/node/.n8n-files/monday-report, the Docker default).
3. On n8n 1.x and later, allow that folder: set N8N_RESTRICT_FILE_ACCESS_TO to it (this is Run 1's crash in the video).
4. Press "Run now (test)". The email body lands in the outbox folder.
5. To send it for real, swap the "Outbox" node for a Send Email or Gmail node with your own credentials.

## The fix from Run 2
Dates in the cafe and wholesale files are DD/MM/YYYY. new Date("02/12/2026") reads that as 12 February, with no error. The workflow parses day, month and year by hand.

Sample data is for a fictional coffee roaster, made for this episode.
