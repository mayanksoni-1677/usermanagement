# UserHub — ASP.NET Core 8 Web API

A production-ready **Auth & User Management REST API** built with:

- ✅ ASP.NET Core 8 Web API
- ✅ JWT Bearer Authentication
- ✅ Entity Framework Core + SQLite
- ✅ Swagger / OpenAPI (with JWT support)
- ✅ BCrypt password hashing
- ✅ Role-based authorization (Admin / User)
- ✅ Interactive SPA frontend (HTML/JS)
- ✅ Auto-seed demo accounts

---

## 🚀 Quick Start

### Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

### Run the Application

```bash
# 1. Restore packages
dotnet restore

# 2. Run the app
dotnet run
```

The API will start at `https://localhost:5001` (or `http://localhost:5000`).

- **Frontend UI:** http://localhost:5000
- **Swagger Docs:** http://localhost:5000/swagger

---

## 🔑 Demo Accounts (Auto-Seeded)

| Email | Password | Role |
|-------|----------|------|
| admin@example.com | Admin@123 | Admin |
| jane@example.com  | User@123  | User  |
| john@example.com  | User@123  | User  |

---

## 📋 API Endpoints

### Auth (`/api/auth`)

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register` | Public | Register new user |
| POST | `/api/auth/login` | Public | Login & receive JWT |
| GET | `/api/auth/me` | Required | Get own profile |
| POST | `/api/auth/change-password` | Required | Change password |
| GET | `/api/auth/verify` | Required | Verify token validity |

### Users (`/api/users`)

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/users` | Admin | List all users (paged, searchable) |
| GET | `/api/users/{id}` | Required | Get user by ID |
| PUT | `/api/users/{id}` | Required | Update user |
| DELETE | `/api/users/{id}` | Admin | Delete user |
| PATCH | `/api/users/{id}/toggle-status` | Admin | Enable/disable user |
| GET | `/api/users/stats` | Admin | User statistics |

---

## 🛠 Project Structure

```
UserManagementAPI/
├── Controllers/
│   ├── AuthController.cs      # Register, Login, Profile, Change PW
│   └── UsersController.cs     # CRUD + Stats + Toggle status
├── Data/
│   └── AppDbContext.cs        # EF Core DbContext + DbSeeder
├── Models/
│   ├── User.cs                # User entity
│   └── DTOs/
│       └── Dtos.cs            # All request/response DTOs
├── Services/
│   └── AuthService.cs        # JWT generation + auth logic
├── wwwroot/
│   └── index.html             # Interactive SPA frontend
├── Program.cs                 # App bootstrap & DI setup
├── appsettings.json           # Config (JWT keys, connection string)
└── UserManagementAPI.csproj   # NuGet packages
```

---

## ⚙️ Configuration (`appsettings.json`)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=usermanagement.db"
  },
  "Jwt": {
    "Key": "MyS3cr3tKey_ChangeInProduction_!@#2024_AtLeast32Chars",
    "Issuer": "UserManagementAPI",
    "Audience": "UserManagementAPIClients",
    "ExpiryMinutes": 60
  }
}
```

> ⚠️ **Change the JWT key in production!** Use environment variables or a secrets manager.

---

## 🗃 Database

Using **SQLite** by default for zero-config setup. To switch to **SQL Server**:

1. Install: `dotnet add package Microsoft.EntityFrameworkCore.SqlServer`
2. Update `appsettings.json`:
   ```json
   "DefaultConnection": "Server=localhost;Database=UserMgmt;Trusted_Connection=true;"
   ```
3. Update `Program.cs`: replace `UseSqlite(...)` with `UseSqlServer(...)`

### EF Migrations

```bash
# Add a migration
dotnet ef migrations add InitialCreate

# Apply migrations
dotnet ef database update
```

---

## 🔐 Using JWT in Swagger

1. Open http://localhost:5000/swagger
2. Call `POST /api/auth/login` to get a token
3. Click **Authorize** (🔒) at the top
4. Enter: `Bearer <your_token>`
5. All secured endpoints are now accessible

---

## 📦 NuGet Packages

| Package | Purpose |
|---------|---------|
| `Microsoft.AspNetCore.Authentication.JwtBearer` | JWT auth middleware |
| `Microsoft.EntityFrameworkCore.Sqlite` | SQLite database |
| `Microsoft.EntityFrameworkCore.Tools` | EF CLI tools |
| `Swashbuckle.AspNetCore` | Swagger/OpenAPI |
| `BCrypt.Net-Next` | Password hashing |
