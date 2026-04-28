# PakiAPPS Frontend

Welcome to the PakiAPPS system repository. This project contains multiple frontend applications managed from a single root directory.

## Project Structure

- **pakiship-fe/pakiship_mobile_fe-main**: The main PakiSHIP mobile application.
- **pakipark-fe/pakipark-fe**: The PakiPark management and customer application.

## Getting Started

### 1. Installation
Run the setup command from the **root directory** to install all dependencies for all sub-projects:

```bash
npm run setup
```

### 2. Running the Applications

Each app runs its own development server. You should run them in **separate terminal windows** to avoid port conflicts.

#### Run PakiSHIP
```bash
npm run start:pakiship
```

#### Run PakiPark
```bash
npm run start:pakipark
```

---

## Troubleshooting

### Broken Styling or Layout
If the app appearance looks incorrect (plain text, missing icons, or broken layout), it is usually due to a stale cache in the styling compiler (NativeWind).

To fix this, restart the app with the **clear flag**:

**For PakiSHIP:**
```bash
npm run start:pakiship -- --clear
```

**For PakiPark:**
```bash
npm run start:pakipark -- --clear
```

### Port Conflicts
If you need to run both apps at the same time and get a "Port already in use" error, you can specify a different port for one of them:
```bash
npm run start:pakipark -- --port 8082
```
