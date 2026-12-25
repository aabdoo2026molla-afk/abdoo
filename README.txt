
Amanah Accounting - Desktop prototype (C# WPF + Dapper)

Contents:
- AmanahAccounting_DDL_and_Procs.sql  -> Run this script on SQL Server (e.g., SQL Server Management Studio) to create DB and sample stored procs.
- AmanahAccounting.Desktop/           -> C# WPF project skeleton (open in Visual Studio 2022+)

Quickstart:
1. Run the SQL script on your SQL Server instance (e.g., SQL Server Express).
2. Open the folder AmanahAccounting.Desktop in Visual Studio (or create a solution and add the project).
3. Restore NuGet packages (Dapper, Microsoft.Data.SqlClient, CommunityToolkit.Mvvm).
4. Update the connection string in MainWindow.xaml.cs.
5. Build and run. Click 'New Invoice' to test CreateSalesInvoice stored proc.

Notes:
- This is a starter skeleton to accelerate development. For production, add authentication, validation, detailed UI for invoices, error handling, and deployment packaging.
