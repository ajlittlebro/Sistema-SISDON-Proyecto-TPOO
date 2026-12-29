# SISDON – Desktop Sales & Inventory System

Desktop application developed in 2024 by a team of six students for the course *Taller de Programación Orientada a Objetos* (FIME, UANL) for a local tortilla shop: digital management of inventory, customers, employees and sales. The project was selected for presentation at FIME's 25th Institutional Projects Colloquium.

**[Watch the application](https://alain-tolentino-portfolio.vercel.app/media/sisdon.mp4)** (81 seconds, no sound; all data shown is made up)

## Features

- **Login** with employee accounts (parameterized OLE DB query)
- **Customers** – create, edit, search and delete customer records
- **Inventory** – product stock management
- **Users / employees** administration
- **Point of sale** (`Realizar Venta`) – build a sale, calculate totals and print a sales ticket (`PrintDocument`)
- **Sales history** – view and review registered sales

## Tech stack
| Area | Technology |
| --- | --- |
| Language / UI | C# · Windows Forms (.NET Framework 4.7.2) |
| Database | Microsoft Access (`.accdb`) via OLE DB (`Microsoft.ACE.OLEDB.12.0`) |
| Data access | `OleDbConnection` / typed DataSets and TableAdapters |
| IDE | Visual Studio |

## Run locally
Requirements: Windows, Visual Studio with the .NET desktop workload, and the [Microsoft Access Database Engine](https://www.microsoft.com/download/details.aspx?id=54920) (ACE OLE DB provider).

1. Open `Sistema-SISDON-Proyecto-TPOO.sln` in Visual Studio.
2. Restore NuGet packages and build.
3. Run the project – the Access database file is copied to the output directory.

GitHub Actions builds the project on every push.

Sample login: user `Demo`, password `demo`. The database only contains fictitious records, and the address, e-mail and phone number on the ticket are placeholders.

## Known limitations
This is coursework from 2024 and is kept as it was built. It is not meant for production use.
- Employee passwords are stored in plain text.
- Many queries are parameterized, but some in the CRUD forms, such as updating a customer, still concatenate user input into SQL.
- The invoice preview applies a fixed 18 % tax rate.

## License
GPL-3.0 – see `LICENSE.txt`.

## Maintainer
Alain Tolentino, member of the original team – [Portfolio](https://alain-tolentino-portfolio.vercel.app/en/) · [GitHub](https://github.com/ajlittlebro)
