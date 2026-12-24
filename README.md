# IdentitySuite Example SPA

This repository provides a practical example of using **IdentitySuite** with multiple Single Page Applications (SPAs) and a centralized server for OpenID Connect authentication.

It accompanies the step-by-step guide published on the blog:  
👉 [Authentication made easy with IdentitySuite](https://identitysuite.net/blog/identitysuite/authentication-made-easy-guide)

---

## 📂 Repository Structure

The solution is organized into two main folders:

- **Clients/**
  - **AngularApp** → sample integration with Angular
  - **BlazorApp** → sample integration with Blazor WebAssembly
  - **ReactApp** → sample integration with React

- **Server/**
  - **IdentitySuiteServer** → ASP.NET Core server configured with IdentitySuite as the OpenID Connect Provider

---

## 🚀 Goals of this Example

- Demonstrate how to configure **IdentitySuite** as an OIDC server in ASP.NET Core.  
- Provide integration samples with different SPA frameworks (Angular, Blazor, React).  
- Highlight security best practices (PKCE, redirect URIs, token handling).  

---

## ▶️ First run

1. Trust the ASP.NET Core development certificate, if you haven't already: `dotnet dev-certs https --trust`
2. Open `Server/IdentitySuite/IdentitySuite/identitySuiteSettings.Development.json` and, before starting the server:
   - check the connection string in `ConnectionStrings` (SQL Server LocalDB by default)
   - in the `Database` section change `"Initialize": false` to `"Initialize": true`, so that the database is created
3. From the `Server/IdentitySuite` folder, start the server on `https://localhost:5000`, the address used by all the clients: `dotnet run --launch-profile https`
4. Look in the console for the line `Generated initial password for seed user admin@IdentitySuite.local` and **save the password**: it is random and is written only once. The same line is in the `IdentitySuite/logs` folder

The first run creates the database, registers the three sample clients and sets `"Initialize"` back to `false`. From then on just start the server: step 2 is no longer needed.

> **Warning**: `"Initialize": true` **deletes and recreates** the database in the connection string. Set it again only to start from scratch, and never point it to a database you want to keep.

With the server running, start one or more clients from their folder:

| Client | Folder | Commands | Address |
| --- | --- | --- | --- |
| Blazor | `Clients/BlazorApp` | `dotnet run --launch-profile https` | `https://localhost:5010` |
| Angular | `Clients/AngularApp` | `npm install`, then `npm start` | `http://localhost:4200` |
| React | `Clients/ReactApp` | `npm install`, then `npm start` | `http://localhost:3000` |

---

## 🔗 Useful Resources

- [IdentitySuite Official Website](https://identitysuite.net)  
- [Full step-by-step guide on the blog](https://identitysuite.net/blog/identitysuite/authentication-made-easy-guide)

---

## ⚖️ License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
