
<!-- About the Project -->
## About the Project
Trizy is a modern e-commerce platform that brings personalized shopping experiences to users. With AI powered suggestions, a modern cart system, and a user friendly interface, Trizy allows customers to explore, like, purchase and review products. The platform also includes a unique trial system. It allows users to test products for specific time periods.


### Screenshots

<img width="1920" height="1080" alt="Screenshot 2026-05-13 224119" src="https://github.com/user-attachments/assets/40e1f56a-592a-4d62-aa9b-d591bd0d820e" />
<img width="1920" height="1080" alt="Screenshot 2026-05-13 224139" src="https://github.com/user-attachments/assets/178b26c3-9f3d-4c3d-a033-852fe4069db8" />
<img width="1920" height="1080" alt="Screenshot 2026-05-13 224148" src="https://github.com/user-attachments/assets/f82ce8a8-dd26-4347-9347-b09e8d7ff64f" />
<img width="1920" height="1080" alt="Screenshot 2026-05-13 224252" src="https://github.com/user-attachments/assets/a891b294-63d9-4e51-afaf-44843ae502bf" />
<img width="1920" height="1080" alt="Screenshot 2026-05-13 224422" src="https://github.com/user-attachments/assets/0bfa50ec-df60-4173-8ad7-93700ef594c3" />
<img width="1920" height="1080" alt="Screenshot 2026-05-13 224522" src="https://github.com/user-attachments/assets/a9f401c1-858c-4db0-b9ce-0c5536f8b708" />
<img width="1920" height="1080" alt="Screenshot 2026-05-13 224536" src="https://github.com/user-attachments/assets/d825081f-9247-4b8d-8fed-b7dfdbb175b7" />
<img width="1920" height="1080" alt="Screenshot 2026-05-13 224635" src="https://github.com/user-attachments/assets/9ce7665c-b75e-41f6-9aae-3add3a06530d" />
<img width="1920" height="1080" alt="Screenshot 2026-05-13 224651" src="https://github.com/user-attachments/assets/44aa926d-d75a-45bd-a751-179855b5d9bd" />
<img width="1920" height="1080" alt="Screenshot 2026-05-13 224703" src="https://github.com/user-attachments/assets/0de74916-797b-4fac-9961-59a679726957" />
<img width="1920" height="1080" alt="Screenshot 2026-05-13 224739" src="https://github.com/user-attachments/assets/687c445f-5785-4504-a17b-00104fc4f124" />
<img width="1920" height="1080" alt="Screenshot 2026-05-13 224855" src="https://github.com/user-attachments/assets/d47cc77e-6bca-4cde-9e79-f56cddff64d0" />
<img width="1920" height="1080" alt="Screenshot 2026-05-13 232211" src="https://github.com/user-attachments/assets/07920190-cea4-41ac-972e-2366bef6cf90" />
<img width="1920" height="1080" alt="Screenshot 2026-05-13 232842" src="https://github.com/user-attachments/assets/27d00b3f-e0ee-447f-8b84-bd997b455b52" />
<img width="1920" height="1080" alt="Screenshot 2026-05-13 232921" src="https://github.com/user-attachments/assets/ca88b3e7-e212-48e0-907b-5d7c3d020c97" />

<!-- Features -->
### Features
- BLoC
- MVVM
- DI
- GoRouter
- Modern UI Design
- Nested Category System
- Optimized Product Search System
- Trial Products
- AI Product Suggestions
- Stripe Payment
- SQLite (Drift) Local Database
- and many more...

<!-- Color Reference -->

<!-- TechStack -->
### Tech Stack

<details>
  <summary>Client</summary>
  <ul>
    <li><a href="https://flutter.dev/">Flutter</a></li>
  </ul>
</details>

<details>
  <summary>Server</summary>
  <ul>
    <li><a href="https://nodejs.org/">Node.js</a></li>
    <li><a href="https://expressjs.com/">Express.js</a></li>

  </ul>
</details>

<details>
<summary>Database</summary>
  <ul>
    <li><a href="https://www.mongodb.com/">MongoDB</a></li>
    <li><a href="https://redis.io/">Redis</a></li>
  </ul>
</details>

<details>
<summary>DevOps</summary>
  <ul>
    <li><a href="https://railway.com/">Railway</a></li>
  </ul>
</details>

### 🎨 Color Reference

| Color                | Hex Code  | Preview                                           |
|----------------------|-----------|---------------------------------------------------|
| Primary Color        | `#F34147` | ![Primary Color](https://github.com/user-attachments/assets/f2f29b40-c878-4316-9f1a-5c84ed49f2b9)        |
| Primary Color Darker | `#D8373D` | ![Primary Color Darker](https://github.com/user-attachments/assets/d56c362e-830d-4dfe-838f-cdcbe2f89a66) |
| Secondary Color      | `#FFFFFF` | ![Secondary Color](https://github.com/user-attachments/assets/659cb839-bd75-4b16-9ee0-7ddb983668b4)    |
| Text Color           | `#000000` | ![Text Color](https://github.com/user-attachments/assets/ce356ee9-eac3-4f85-913f-67a4e0320c17)              |


<!-- Prerequisites -->
<!-- Installation -->
### Installation

Run these in your project folder's terminal:

You need to install the flutter packages:

```bash
flutter pub get
```
Generate files for drift local database:

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

<!-- Env Variables -->
### Environment Variables

To run this project, you will need to add the following environment variables to your .env file.

First create a file in the main project folder named: `.env` (same level with your pubspec.yaml)

**If you don't want to setup your own server**, I have the following credentials for you to use:

    STRIPE_PUBLISHABLE_KEY=pk_test_51QYkVh035QmbFUX7DbEHEikKmOetjTaWlDbxdiTtUwr1va85c9YIz3fA0BfnevLrS1odICjXSM29mbfXJyIzeds000ixWNliyz
    BASE_BACKEND_URL=https://trizybackendlive-production.up.railway.app


I strongly recommend using your own server, because if the usage of the above resources' usage exceeds a certain limit, unfortunately, I may have to revoke the credentials I provided.

**If you use your own server**:

In your `.env` file put these:

`STRIPE_PUBLISHABLE_KEY` -> You can get this from Stripe via creating an account and using the test mode, see backend's  [readme](https://github.com/demirelarda/TrizyBackend/blob/master/README.md)  for detailed information about Stripe.

`BASE_BACKEND_URL`  -> Where you deploy the server, just use the URL without any parameters like this: https://example.com (App has the /api/route by default.)

File content should look like that:

    STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key_here
    BASE_BACKEND_URL=your_base_server_url_here





