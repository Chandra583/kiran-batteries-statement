# Kiran Batteries statement maker

A one-page web tool that builds the monthly **Material Received & Microtek Scheme Statement** as an A4 PDF.

**Open it:** https://chandra583.github.io/kiran-batteries-statement/

## How to use

1. Fill in **Your business** once: address, GSTIN, phone number and email. These print on the PDF letterhead.
2. Pick the **month** and **supplier**. Supplier GSTIN and address are optional.
3. Type each invoice in the table: date, invoice number, basic amount and invoice total.
   - GST is worked out as invoice total minus basic amount.
   - Leave the invoice total empty to use basic + 18%.
   - A row turns red if its GST isn't 18% of the basic amount.
4. Check the preview, then click **Download PDF**.

**Start next month** clears the invoices but keeps your business details. **Undo** brings back the last change.

## Notes

- Everything you type is saved only in the browser you use. Nothing is sent to a server.
- Free trolleys are counted as one for every complete ₹30,000 of basic purchase, excluding GST. You can change the slab on the page.
- The PDF is made in the browser with [jsPDF](https://github.com/parallax/jsPDF) 2.5.1, loaded from cdnjs.
