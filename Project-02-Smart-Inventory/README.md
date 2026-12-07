Project 02 — Smart Inventory: Automatic Low Stock Alert

1. Project Overview
   Smart Inventory is a simple inventory automation system built using n8n.
   The workflow automatically checks product stock levels from Google Sheets and sends an email notification when a product's stock reaches or falls below its minimum stock
   level.

2. Problem
   Small business owners often check their inventory manually.
   This can cause several problems:
    - Forgetting to check product availability.
    - Running out of stock without noticing.
    - Spending too much time monitoring inventory.

3. Solution
   This project automates the inventory monitoring process using n8n.
   The workflow reads product data from Google Sheets, compares the current stock with the minimum stock level, and sends an email notification when stock is low.

4. Tools & Technologies
    - n8n — Workflow automation
    - Google Sheets — Inventory database
    - Gmail — Email notifications

5. Workflow Architecture
   Manual Trigger → Google Sheets → IF Node → Gmail

   Workflow Logic
   - Manual Trigger starts the workflow.
   - Google Sheets retrieves product inventory data.
   - IF Node checks whether Stock is less than or equal to Minimum Stock.
   - If TRUE, Gmail sends a low-stock notification.
   - f FALSE, no email is sent.

6. Testing Data

   
   <img width="320" height="219" alt="Screenshot 2026-12-07 114252" src="https://github.com/user-attachments/assets/43eeb933-537f-4104-b004-b045a35839e0" />

8. Testing Results
   The workflow was successfully tested using four simulated product records.
    - 4 product records were processed.
    - 2 products triggered email notifications.
    - 2 products did not trigger notifications.
    - Both low-stock notification emails were successfully received.

9. Key Concepts Learned
    - Manual Trigger
    - Google Sheets integration
    - IF Node and conditional logic
    - n8n Expressions
    - Gmail integration
    - Workflow testing

10. Project Status
    Completed — Core workflow successfully tested.

11. Screenshots

      Workflow Overview

    
       <img width="778" height="272" alt="Screenshot 2026-12-07 114514" src="https://github.com/user-attachments/assets/437e0a3f-85fe-4632-9625-c0ddc966b0f6" />

      Email Confirmation

    
       <img width="194" height="342" alt="Screenshot 2026-12-07 114202" src="https://github.com/user-attachments/assets/86298aa5-c2d0-4520-83ce-d1fea6a5554d" />

*This project was created as part of my n8n automation learning portfolio.*
