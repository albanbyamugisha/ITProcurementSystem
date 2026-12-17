# IT Procurement Request System

A desktop app where individuals and organisations request IT equipment and services at fixed UGX prices, and staff approve, buy, deliver and track them. It was my individual Object Oriented Programming II project, Year 2 Semester 1, B.Sc. Software Engineering.

## What it does

- Registration and login for Individual and Organisation accounts. Public registration always creates a Requester.
- A catalogue of 15 preset items (laptops, monitors, printers, networking, installation, maintenance, training and others) with fixed prices. See `docs/catalogue.md`.
- Requesters build a request from the catalogue, then confirm or decline the priced order.
- Purchasers collect internal supplier quotations. Managers approve or reject one, and a rejection needs a reason.
- Deliveries record serial numbers per unit and create inventory. Service work has a status and a completion date.
- Admins manage users, departments, vendors, inventory and the catalogue.
- Notifications, and PDF reports for an account, a user's history, a single request and the user list.
- Forgot Password creates a temporary password, and the user must change it at the next login.

| Role | Main screens |
| --- | --- |
| Requester | Requests, My Requests, My Orders |
| Purchaser | Supplier quotations, Deliveries, Services, Inventory, Vendors |
| Manager | Supplier review and approval, Inventory, Vendors |
| Admin | Users, Departments, Vendors, Inventory, catalogue editing, user reports |

## Tech stack

<table>
  <tr>
    <td align="center"><img src="docs/icons/java.svg" width="36" height="36" alt=""><br>Java</td>
    <td align="center"><img src="docs/icons/mysql.svg" width="36" height="36" alt=""><br>MySQL</td>
    <td align="center"><img src="docs/icons/mariadb.svg" width="36" height="36" alt=""><br>MariaDB</td>
    <td align="center"><img src="docs/icons/apachenetbeanside.svg" width="36" height="36" alt=""><br>NetBeans</td>
  </tr>
</table>

- Java Swing, with 17 NetBeans `.form` files (each kept next to its `.java` file)
- JDBC with MySQL or MariaDB (21 tables)
- iText 5.5.5 for the PDF reports
- DejaVu Sans font bundled for the PDFs, with its licence in `src/itprocurementsystem/resources/DejaVu-LICENSE.txt`
- NetBeans, with the project set to JDK 26

## How to run it

1. Start MySQL or MariaDB on port 3306 (I use XAMPP). The app connects to database `it_procurement_db` as user `root` with an empty password. These values are in `src/itprocurementsystem/DBConnection.java`.
2. On a fresh install, run `db/it_procurement_schema.sql`. Later additions are applied by the app when it starts.
3. Put `mysql-connector-j-26.7.0.jar` and `itextpdf-5.5.5.jar` in a `lib/` folder. They are not in the repository.
4. Open the project in NetBeans and use Run Project (main class `ITProcurementSystem`).
5. To make the first Admin, register normally, then put that username and the role `Admin` into `db/promote_staff.sql` and run it. Log out and in again.

I could not compile or run it while preparing this README, because the MySQL server and the two JAR files were not available.

## How it works

Form classes (`LoginFrame`, `MainFrame`, the `*Panel` classes) handle the screen. The `*DAO` classes check the user's role and do the database work. Small classes such as `RequestItem`, `QuotationItem` and `DeliveryUnit` hold the data. `PdfReports` draws the PDFs.

To read the code, start with `ITProcurementSystem`, `DBConnection`, `LoginFrame`, `UserDAO`, `Session`, then `MainFrame`. Then follow a request through `RequestPanel`, `RequestItem` and `RequestDAO`.

```text
src/itprocurementsystem/   forms, DAO classes, data classes, PDF code, logo and font
db/                        schema, upgrade scripts, ER diagram (.mwb, .pdf, .png, .svg)
docs/                      catalogue.md, workflow.md
test/                      WorkflowTest, VendorButtonsTest, run-tests.sh
```

![ER diagram](db/it_procurement_er.png)

The ER diagram is an older export from MySQL Workbench and may not show every table.

## Tests

`bash test/run-tests.sh` compiles the sources and runs `WorkflowTest` and `VendorButtonsTest`. It needs a separate MySQL test server on port 3307 (it refuses 3306), the two JARs in `lib/`, and the `mysql` client. It resets only the `procurement_test` database. The checks cover registration, roles, fixed prices, order decisions, deliveries, PDF output and the vendor buttons.

My earlier notes say the last run passed 105 workflow checks and 23 vendor button checks. I did not run the tests again for this README.

## Known limits

- Password recovery only asks for a username and full name. That is fine for a class project but not safe for real use.
- Passwords are hashed with SHA-256 without a salt, which is a weak choice.
- The database settings are written in the code, not read from a config file.
- There are no taxes, discounts, delivery charges or payments.
