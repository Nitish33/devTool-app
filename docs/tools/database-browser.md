# Database

SQLite database browser for React Native apps.

See your app's SQLite data while you build it, and change it when you need to. You can also open any SQLite file from your Mac.

## 1. Open the Database browser

Click **Database browser** under **App** in the sidebar.

<p align="center"><img src="../features/images/database-browser-open-sidebar.webp" alt="Database browser highlighted under App in the sidebar" width="220"></p>

If your app is running in dev mode, it opens by itself. If not, pick it from the list of installed apps.

Your databases are on the left. Open one to see its tables, then click a table.

<p align="center"><img src="../features/images/database-browser-list.webp" alt="The database list, with one database opened to show its tables and row counts highlighted" width="310"></p>

- **App** has your app's own databases
- **WebView storage** has what web pages saved inside your app, like localStorage
- **System** has the ones the system made. You will rarely need it

## 2. Browse tables and rows

Looking for something? Type in **Filter rows**.

<p align="center"><img src="../features/images/database-browser-rows.webp" alt="The rows of a product table, with the Filter rows box highlighted" width="820"></p>

### Sort by a column

Click a column name to sort. Click again to reverse it.

<p align="center"><img src="../features/images/database-browser-sort.webp" alt="The rating column header highlighted, with an arrow showing the sort order" width="700"></p>

### View a row

A wide table is hard to read. Click a row's **Size** to see it top to bottom. Use the arrows to move between rows, or **JSON** to copy the row.

<p align="center"><img src="../features/images/database-browser-row.webp" alt="A row size highlighted, with the whole row listed in a panel on the right" width="820"></p>

### Edit a row

Double-click a row, change what you need, and click **Save** (or press **⌘Return**).

<p align="center"><img src="../features/images/database-browser-editor.webp" alt="The row editor with a text box for every column of a product" width="720"></p>

To change just one value, select the cell and press **Enter**.

### Jump to a linked row

If a cell points to another table, it has an arrow. Click it to go to that row.

<p align="center"><img src="../features/images/database-browser-foreign-key.webp" alt="The arrow in a product_id cell highlighted" width="800"></p>

### See the table's structure

**Structure** shows the columns, their types, keys and indexes.

<p align="center"><img src="../features/images/database-browser-structure.webp" alt="The Structure tab highlighted, listing the columns and indexes of the product table" width="800"></p>

## 3. Run queries

Open **Query** and start typing. Table and column names are suggested as you go.

<p align="center"><img src="../features/images/database-browser-suggest.webp" alt="A query being typed, with column and table suggestions highlighted" width="800"></p>

Click **Run** (or press **⌘Return**) to see the result. To keep it, use **Export CSV** or **Export JSON**.

<p align="center"><img src="../features/images/database-browser-export.webp" alt="The result of a query, with the Export CSV and Export JSON buttons highlighted" width="800"></p>

To change data with a query, tick **Allow writes** first. Writes can't be undone.

### Save a query

Click **Save** and give it a name. It will be waiting in the **Saved** list next time.

<p align="center"><img src="../features/images/database-browser-saved.webp" alt="The Save button and the list of saved queries highlighted" width="700"></p>

### Run an old query again

Pick it from **History**, then click **Run**.

<p align="center"><img src="../features/images/database-browser-history.webp" alt="The History list with earlier queries highlighted" width="700"></p>

## 4. Open a database from your Mac

Click **Open database** at the top right and pick any SQLite file, or drop one on the window.

<p align="center"><img src="../features/images/database-browser-open-file.webp" alt="The Open database button highlighted at the top of the Database browser" width="820"></p>

Changes are saved straight to the file, so keep a copy if you need the original.

## 5. Export or replace a database

Click **…** next to a database.

<p align="center"><img src="../features/images/database-browser-export-replace.webp" alt="The menu of a database, with Export database, Export all tables as JSON and Replace with file highlighted" width="760"></p>

- **Export database** saves a copy to your Mac
- **Export all tables as JSON** gives you the data as JSON
- **Replace with file** puts a database from your Mac in its place, handy for testing with another set of data. This can't be undone, so export a copy first

**Read more:** [Sidekito window: your app](../features/devtools-app.md#database-browser)

<!-- Add this tool's own screenshot and video here. Suggested files: ../features/images/database-browser.webp and database-browser.mp4 -->

[← All tools](../../README.md#nb-all)
