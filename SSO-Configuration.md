# SSO(Single Sign-On) Authentication

<details>
<summary><strong>Supported Providers</strong></summary>

- [Google](#google-console-configuration)
- [GitHub](#github-console-configuration)

</details>

## Google Console Configuration

1. Navigate to the [Google Cloud Console](https://console.developers.google.com).
2. Go to **APIs & Services** > **Credentials** > **Create Credentials**.
3. Create a new **OAuth Client ID**.
4. Configure the allowed domains:
   - **Authorized JavaScript origins**: `https://<your-domain>`
   - **Authorized redirect URIs**: `https://<your-domain>/auth/google/callback`

![Google SSO Credentials](https://github.com/user-attachments/assets/41bec400-2017-4707-917a-b8f2befd9a6e)

## GitHub Console Configuration

1. Navigate to the [GitHub Developer Settings](https://github.com/settings/developers).
2. Go to **OAuth Apps** > **New OAuth App**.
3. Fill in the required fields:
   - **Application name**: Your application name
   - **Homepage URL**: `https://<your-domain>`
   - **Application description**: Your application description
   - **Authorization callback URL**: `https://<your-domain>/auth/github/callback`

![GitHub SSO Credentials](https://github.com/user-attachments/assets/f1a72776-448b-4f5a-97e5-1304791ab190)

<details>
<summary><strong>Detailed Guides</strong></summary>

- [Google SSO Setup ](#How-to-Get-Google-Client-ID-and-Client-Secret)
- [GitHub SSO Setup ](#How-to-Get-GitHub-Client-ID-and-Client-Secret)

</details>

## How to Get Google Client ID and Client Secret

Adding Google sign-in to your site simplifies the login process for your users, allowing them to sign in with a single click. To integrate Google OAuth, you'll need a **Client ID** and a **Client Secret**.

> **Note:** You must be signed in to your [Google](https://google.com/) account to generate these credentials.

### Step 1: Open Developer Console
Go to the [Google Developers Console](https://console.developers.google.com/) page.

### Step 2: Create a New Project
Click on the **Select a project** dropdown at the top, select **New Project**, and click **Create**.
![google-client-id-project2](https://github.com/user-attachments/assets/7d541fc5-8ddf-4cc7-b8be-671c2a273fd9)

### Step 3: Name Your Project
Enter your **Project name** and click **Create**.
![google-client-id-new-project3](https://github.com/user-attachments/assets/6d53bb5c-9a53-4a25-a598-b0c1dca5f01e)

### Step 4: Configure OAuth Consent Screen
Click **OAuth consent screen** in the left sidebar. Choose the **User Type** (usually "External") and click **Create**.
![google-client-id-choose-user-type4](https://github.com/user-attachments/assets/bff2ce48-8e75-405b-9afd-f2d327a24ad7)

### Step 5: Fill in App Information
Provide the following details:
*   **Application name**: The name of your website or app.
*   **Support email**: Your contact email.
*   **Authorized domain**: Your website's domain.
*   **Developer contact information**: Your email address.

Click **Save and Continue**.
![google-client-id-oauth-consent-screen5](https://github.com/user-attachments/assets/0db61943-4b5a-4b64-913a-35fe07358a86)

### Step 6: Complete Registration
Complete all four steps in the OAuth consent screen wizard and then click **Back to Dashboard**.
![google-client-id-edit-app-registration6](https://github.com/user-attachments/assets/b3c9bdc5-0955-44b2-ac3c-623c52610fd4)

### Step 7: Create Credentials
Go to the **Credentials** tab, click **Create Credentials**, and select **OAuth client ID** from the dropdown menu.
![google-client-id-creating7](https://github.com/user-attachments/assets/e04985d9-237e-4115-a20c-406c2ca18815)

### Step 8: Select Application Type
Under **Application type**, select **Web application** and enter a name for your OAuth 2.0 client.
![google-client-id-select-application-type8](https://github.com/user-attachments/assets/0fb6a5ac-d658-40f8-9961-0982eca8b00c)

### Step 9: Configure Origins and Redirects
*   **Authorized JavaScript origins**: Enter your site's URL.
*   **Authorized redirect URIs**: Enter the URL where users should be redirected after authenticating with Google.

Click **Create** to proceed.
![google-client-id-create-button9](https://github.com/user-attachments/assets/329b7c7f-6c70-46ad-99f5-6a335259f113)

### Step 10: Secure Your Credentials
Your **Client ID** and **Client Secret** will be generated. **Copy and save them immediately**, as the secret will not be shown again once you leave the page.
![copy-google-client-id-and-client-secret10](https://github.com/user-attachments/assets/8bdd8a3a-5c07-4b05-81e0-55e008411901)

## How to Get GitHub Client ID and Client Secret

Adding GitHub sign-in to your site simplifies the login process for your users, allowing them to sign in with a single click. To integrate GitHub OAuth, you'll need a **Client ID** and a **Client Secret**.

> **Note:** You must be signed in to your [GitHub](https://github.com/) account to generate these credentials.

### Step 1: Open Developer Settings
Go to the [GitHub Developer Settings](https://github.com/settings/developers) page.

### Step 2: Create a New OAuth App
Click on **OAuth Apps** in the left sidebar, then click the **New OAuth App** button.
![Select OAuth Apps](https://github.com/user-attachments/assets/76ab7a4b-8b56-4ea7-b3da-2677d3fedd12)

### Step 3: Register Your Application
Fill in the following details:
*   **Application name**: The name of your website or app.
*   **Homepage URL**: The full URL to your site's homepage (e.g., `https://example.com`).
*   **Application description**: (Optional) A brief description of your app.
*   **Authorization callback URL**: The URL where GitHub should redirect users after authentication (e.g., `https://example.com/login/github/callback`).
*   **Enable Device Flow**: (Optional) Enable this if your app needs to support device authentication.

Click **Register application** to proceed.
![App registration details](https://github.com/user-attachments/assets/a568858c-0b83-43d6-b55a-aa2bacf21e5a)

### Step 4: Retrieve Your Client ID
Once the application is created, your **Client ID** will be displayed automatically on the application settings page.

### Step 5: Generate a Client Secret
The Client Secret is not created by default. To generate one, click the **Generate a new client secret** button.
![Generate Client Secret](https://github.com/user-attachments/assets/4c50bc7f-697f-4fec-8e82-cf2f5859e74b)

### Step 6: Secure Your Client Secret
Your new client secret will be displayed. **Copy and save it immediately**, as it will not be shown again once you leave the page.

![Successfully generated client secret](https://github.com/user-attachments/assets/33f226a6-3f99-4084-baaa-0d79184848f3)


