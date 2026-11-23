# PeerPrep

PeerPrep is a full-stack study-group platform that helps students create, discover, join, and manage study groups. It includes a React web client, an Android client, and a Spring Boot REST API backed by PostgreSQL.

## Features

- User registration and login
- Google OAuth sign-in for the web
- Google sign-in for Android
- User profile management
- Study-group creation and discovery
- Join and leave study groups
- Owner-managed study groups
- Dashboard views for groups and notifications

## Project Structure

```text
.
|-- backend/peerprep/       Spring Boot REST API
|-- web/PeerPrep/           React, TypeScript, and Vite web app
|-- mobile/                 Android application
|-- documentation/          Test plans and regression reports
|-- data/                   Local database data
`-- README.md
```

## Technology Stack

### Web

- React 19
- TypeScript
- Vite
- React Router
- Axios

### Backend

- Java 21
- Spring Boot 3.5
- Spring Security and OAuth2
- Spring Data JPA and Hibernate
- PostgreSQL
- Maven

### Android

- Kotlin
- Android SDK 35
- Retrofit
- Google Sign-In
- Gradle

## Prerequisites

Install the following tools before running the project:

- **Java 21** (required by the backend)
- **Node.js 20 or newer** and npm
- **PostgreSQL database**, such as Supabase
- **Android Studio** if running the mobile app
- **Google OAuth credentials** if testing Google sign-in

Verify the Java and Node installations:

```powershell
java -version
node --version
npm --version
```

The backend build should report Java 21. If Java 17 is active, set JDK 21 for the current PowerShell session:

```powershell
$env:JAVA_HOME="C:\Program Files\Java\jdk-21"
$env:Path="$env:JAVA_HOME\bin;$env:Path"
java -version
```

## Configuration

The backend reads its configuration from environment variables or:

```text
backend/peerprep/.env.properties
```

Copy [backend/peerprep/.env.example](backend/peerprep/.env.example) to `.env.properties`, then fill in your own credentials:

```properties
DB_URL=jdbc:postgresql://<host>:6543/postgres?sslmode=require
DB_USERNAME=<database-username>
DB_PASSWORD=<database-password>

FRONTEND_URL=http://localhost:5173

GOOGLE_ANDROID_CLIENT_ID=<android-oauth-client-id>
GOOGLE_CLIENT_ID=<web-oauth-client-id>
GOOGLE_CLIENT_SECRET=<web-oauth-client-secret>
```

Do not commit `.env.properties` or expose real database passwords and OAuth secrets in source control.

Alternatively, set the values as process environment variables in PowerShell:

```powershell
$env:DB_URL="jdbc:postgresql://<host>:6543/postgres?sslmode=require"
$env:DB_USERNAME="<database-username>"
$env:DB_PASSWORD="<database-password>"
$env:FRONTEND_URL="http://localhost:5173"
$env:GOOGLE_ANDROID_CLIENT_ID="<android-oauth-client-id>"
$env:GOOGLE_CLIENT_ID="<web-oauth-client-id>"
$env:GOOGLE_CLIENT_SECRET="<web-oauth-client-secret>"
```

Environment variables set in PowerShell apply only to that terminal session.

### Google OAuth Setup

In Google Cloud Console:

1. Create or select a project.
2. Configure the OAuth consent screen.
3. Create a Web application OAuth client.
4. Add this authorized redirect URI:

   ```text
   http://localhost:8081/login/oauth2/code/google
   ```

5. Add this authorized JavaScript origin:

   ```text
   http://localhost:5173
   ```

6. Add the Web and Android client IDs to the backend configuration as described above.

Google sign-in variables are optional for starting the backend, but they are required to use Google authentication.

## Running the Web Application

Open two terminals from the repository root.

### Terminal 1: Start the Backend

Windows:

```powershell
$env:JAVA_HOME="C:\Program Files\Java\jdk-21"
$env:Path="$env:JAVA_HOME\bin;$env:Path"
cd backend\peerprep
.\mvnw.cmd spring-boot:run
```

The API will be available at:

```text
http://localhost:8081
```

The backend loads `.env.properties` automatically if that file exists.

### Terminal 2: Start the Web Client

```powershell
cd web\PeerPrep
npm install
npm run dev
```

Open:

```text
http://localhost:5173
```

The web client is configured to communicate with `http://localhost:8081` by default.

For an alternate API URL, copy `web/PeerPrep/.env.example` to `web/PeerPrep/.env.local` and set:

```properties
VITE_API_BASE_URL=http://localhost:8081
```

## Running the Android Application

1. Open the `mobile` directory in Android Studio.
2. Install an Android emulator or connect an Android device.
3. Confirm `10.0.2.2:8081` is configured as the backend address for an emulator.
4. Configure the Google Android/Web client IDs for your OAuth setup.
5. Start the backend on port `8081`.
6. Run the app with Android Studio or Gradle:

```powershell
cd mobile
.\gradlew.bat assembleDebug
```

The Android emulator uses `10.0.2.2` to reach the host machine's `localhost`.

## Database

For a hosted Supabase PostgreSQL database:

- Use the Supabase pooler host and database credentials.
- Include `sslmode=require` in the JDBC URL.
- Use the transaction pooler port `6543` for this configuration.
- Resume or unpause the Supabase project before starting the backend.

Example JDBC URL format:

```text
jdbc:postgresql://<pooler-host>:6543/postgres?sslmode=require
```

Hibernate is configured with `ddl-auto=update`, so application tables are created or updated automatically at startup.

## Testing

Run the backend tests:

```powershell
cd backend\peerprep
.\mvnw.cmd test
```

Run the web build and lint checks:

```powershell
cd web\PeerPrep
npm run build
npm run lint
```

Run Android unit tests:

```powershell
cd mobile
.\gradlew.bat testDebugUnitTest
```

Run the backend API regression script while the backend is running:

```powershell
.\documentation\scripts\run-backend-regression.ps1
```

Additional test and regression information is in [documentation/TEST_PLAN.md](documentation/TEST_PLAN.md).

## API Overview

The backend exposes REST endpoints under `/api`, including:

```text
POST /api/auth/register
POST /api/auth/login
POST /api/auth/google
PUT  /api/users/profile
POST /api/study-groups
GET  /api/study-groups/dashboard?userEmail=<email>
POST /api/study-groups/{id}/join
POST /api/study-groups/{id}/leave
DELETE /api/study-groups/{id}?userEmail=<email>
```

The Spring application is configured on port `8081`.

## Troubleshooting

### Backend reports `release version 21 not supported`

The terminal is using Java 17 or an older JDK. Set `JAVA_HOME` and `Path` to JDK 21 before running Maven.

### `tenant/user ... not found`

- Confirm the Supabase project is running.
- Verify the database username and pooler host.
- Check whether the database password was recently changed.
- Use the correct pooler JDBC URL with `?sslmode=require`.

### `password authentication failed`

Reset or update `DB_PASSWORD` in `.env.properties` or the current PowerShell session.

### `Client id of registration 'google' must not be empty`

Set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`, or run the backend with Google configuration disabled only if OAuth sign-in is not needed.

### Web app cannot reach the backend

- Confirm the backend is running on port `8081`.
- Confirm `FRONTEND_URL=http://localhost:5173`.
- Check browser CORS/network errors.
- Verify `VITE_API_BASE_URL` in `web/PeerPrep/.env.local` if present.

### Android emulator cannot reach the backend

Use `http://10.0.2.2:8081/` for the Android emulator. Physical devices must use the host computer's LAN IP address instead.

## Security

Never commit database passwords, OAuth client secrets, `.env.properties`, `.env.local`, or other credentials. If credentials have been shared or exposed, rotate them immediately and update the local environment files.
