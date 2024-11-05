# Adding new data providers

There are two main ways to add new DataProviders:

- As a single file module
- As a complex module made of multiple files

After implementing the data provider in the backend, it needs to be integrated with the frontend as well.

Before implementing new data providers it's important to understand how the codebase works.

## `data_providers` module overview

The platform's architecture includes a dynamic loader that scans the `data_providers` directory at runtime, looking for any modules that contain `DataProvider` classes.
It automatically recognizes these classes based on their structure and the presence of specific attributes and methods that match the expected `DataProvider` interface.

You do not need to manually register new `DataProvider` classes anywhere in the codebase.
The dynamic loader takes care of recognizing and incorporating your class into the platform's available data providers.
This process simplifies the integration of new data sources and reduces the potential for errors during the setup phase.

## Single File Module

This tutorial will guide you through the process of adding a new data provider to the Data-Driven Surveys platform using the provided `template.py` file as a starting point. A data provider is an online service (e.g., Fitbit, Instagram, GitHub) from which you can fetch data to use in your surveys.

### Step 1: Copy the Template

Start by copying the `template.py` file. Rename it to something appropriate for your new data provider, such as `mydataprovider.py`.

### Step 2: Define Basic Information

In your new file, you'll need to update several placeholders and definitions to match the specifics of your data provider.

- **`app_creation_url`**: The URL where users can create a new application with the data provider to obtain API credentials.
- **`instructions_helper_url`**: A link to the documentation or instructions for creating an application and obtaining credentials.

Example:

```python
app_creation_url: str = "https://dataprovider.com/settings/apps/new"
instructions_helper_url: str = "https://docs.dataprovider.com/en/apps/creating-dataprovider-apps/"
```

### Step 3: Implement OAuth Client Initialization

You must implement the OAuth client initialization in the `init_oauth_client` method. This involves setting up the OAuth client with the necessary credentials and configuration.

Example:

```python
def init_oauth_client(self, *args, **kwargs) -> None:
    self.oauth_client = MyAPIOAuthClient(client_id=self.client_id, client_secret=self.client_secret, redirect_uri=self.redirect_uri)
```

### Step 4: Implement API Client Initialization

In the `init_api_client` method, initialize your API client using the access token and refresh token. This client will be used to make authenticated requests to the data provider.

Example:

```python
def init_api_client(self, access_token: str = None, refresh_token: str = None, code: str = None) -> None:
    self.api_client = MyAPI(access_token=access_token)
```

### Step 5: Define Authorization and Token Methods

Implement methods for OAuth flows, such as getting the authorization URL, exchanging a code for a token, and revoking tokens.

- **`get_authorize_url`**: Returns the URL where users can authorize the application.
- **`request_token`**: Exchanges a code for an access token and refresh token.
- **`revoke_token`**: Revokes the given token.

Example:

```python
def get_authorize_url(self, builtin_variables: list[dict], custom_variables: list[dict] = None) -> str:
    return self.oauth_client.get_authorization_url()

def request_token(self, code: str) -> Dict[str, Any]:
    return self.oauth_client.exchange_code_for_token(code)

def revoke_token(self, token: str) -> bool:
    return self.oauth_client.revoke_token(token)
```

### Step 6: Implement Data Fetching

For each data category you wish to support, implement a method to fetch data from the data provider. Use the `ExampleDataCategory` class as a template for creating your own data categories.

Example:

```python
class UserDataCategory(DataCategory):
    # Define data_origin, custom_variables_enabled, api, and cv_attributes as needed
    ...
```

### Step 7: Test Your Data Provider

Before integrating your new data provider into the Data-Driven Surveys platform, thoroughly test it to ensure it can authenticate, fetch data, and handle errors gracefully.

### Step 8: Integrate and Document

Once tested, integrate your data provider into the platform according to the project's structure and document its usage in the `README.md` and the project wiki.

By following these steps, you can extend the Data-Driven Surveys platform to include data from a wide range of online services, enhancing the capabilities and flexibility of your surveys.

***

## Multiple Files Module

The `template_complex` module serves as a scaffold for adding new data providers that have complex APIs or don't have any API package available. This tutorial will guide you through the steps to add a new data provider using this module as a starting point.

### Step 1: Copy and Rename the Template Module

The first step in adding a new data provider is to make a copy of the entire `template_complex` directory located at `ddsurveys/data_providers/template_complex`. After copying, rename the directory to reflect the name of the new data provider you are integrating, such as `my_data_provider`.

### Step 2: Understand the Module Structure

The `template_complex` module contains the following files:

- `__init__.py`
- `api.py`
- `data_category.py`
- `template_complex.py`

Each file plays a specific role in the integration of a new data provider:

#### `api.py`

This file is intended as a placeholder for your data provider's API client. If your data provider requires custom API interactions, you will implement them here. This includes authentication, making requests, handling responses, and any other API-specific logic.

#### `data_category.py`

This file demonstrates how to structure classes that represent different categories of data available from your data provider. As your integration grows in complexity, you may find it beneficial to split these categories into separate files for clarity and maintainability.

#### `template_complex.py`

This file contains the main `TemplateComplexDataProvider` class, which orchestrates the authentication flow, data fetching, and overall integration with the Data-Driven Surveys platform. You will need to rename this class to match your data provider and customize its functionality.

#### `__init__.py`

This file should import the main DataProvider class from your renamed `template_complex.py` file to make it accessible to the rest of the application.

### Step 3: Customize the Module

After understanding the purpose of each file, begin customizing the module to fit your data provider:

1. **API Client (`api.py`)**: Replace the placeholder code with your implementation of the API client. This will involve setting up methods for authenticating requests, fetching data, and handling any API-specific behaviors.

2. **Data Categories (`data_category.py`)**: Modify or add new classes to represent the different types of data your provider offers. Implement methods for fetching and processing this data. Consider splitting complex data categories into separate files for better organization.

3. **DataProvider Class (`template_complex.py`)**: Rename and update the `TemplateComplexDataProvider` class to utilize your custom API client and data categories. This includes customizing methods for authentication, data fetching, and integrating with the Data-Driven Surveys platform.

4. **Initialization (`__init__.py`)**: Ensure your main DataProvider class is correctly imported in the `__init__.py` file to make it accessible throughout the application.

### Step 4: Implement Your Custom Logic

Within the code, you will encounter ellipses (`...`) indicating places where you need to insert your implementation. Carefully replace these ellipses with your data provider-specific logic, ensuring that you address all aspects of authentication, data fetching, and error handling.

### Step 5: Test and Document

Thoroughly test your new data-provider integration to ensure it functions correctly within the Data-Driven Surveys platform. Pay special attention to the authentication flow, data accuracy, and error handling. After testing, document the setup process, usage instructions, and any other relevant information to facilitate future integrations and maintenance.

By following these steps, you can successfully add a new data provider to the Data-Driven Surveys platform, expanding its capabilities and enabling more dynamic and data-driven survey experiences.

***

## Integrating Data Providers with the Frontend

To integrate a new data provider with the frontend of the Data-Driven Surveys platform, follow these steps to update `resources.json` and add the data provider icon:

### Step 1: Update `resources.json`

1. **Locate the `resources.json` File**: This file can be found here: `frontend/src/i18n/resources.json`

2. **Open `resources.json` for Editing**: Use a text editor or an IDE to open the file.

3. **Add the information required for Your Data Provider**: You will need to insert entries in multiple areas.
    1. Within the `resources.json` file navigate to: en > translation > api > ddsurveys > data_providers
    2. Add a new object with the following structure:

        ```json
        "dp_name": {
              "form_field_name.helper_text": "",
              "form_field_name.label": "",
              "instructions.helper_url": "https://...",
              "instructions.text": "Instructions for how to configure the OAuth app can be found here:"
            },
        ```

         - Note: You will need to add form fields for each `FormField` that was used in the python class.
         - `dp_name`: The name of the data provider in lowercase. The name should match the lower case python class name after removing `DataProvider` from the class name.
         - `form_field_name.helper_text`: The helper text that will be shown next to the form field.
         - `form_field_name.label`: The label of the form field.
         - `instructions.helper_url`: The URL to documentation explaining how to create the app required to access the data provider.
         - `instructions.text`: The helper text to show to the user.
    3. Navigate to: en > translation > ui > badges
    4. Add a new object with the following structure:

        ```json
        "dp_name": {
            "alt": "DP_Name",
            "label": "DP_Name"
          }
        ```

         - `dp_name`: The name of the data provider in lowercase. The name should match the lower case python class name after removing `DataProvider` from the class name.
         - `alt`: The formatted name of your data provider, e.g., `Instagram` or `Fitbit`
         - `label`: The formatted name of your data provider, e.g., `Instagram` or `Fitbit`
4. **Save Your Changes**: After adding the new entry, save the `resources.json` file.

### Step 2: Add the Data Provider Icon

1. **Prepare Your Icon**: Ensure the icon for your data provider is in a web-friendly format (SVG or PNG are recommended) and is sized appropriately for display in the UI.

2. **Add Your Icon to the Directory**: Copy your icon file into the `frontend/public/svg/logo` directory. Make sure the filename matches this pattern: `dp_name-logo.svg`. Here `dp_name` is the of the data provider in lowercase. The name should match the lower case python class name after removing `DataProvider` from the class name.

3. **Ensure the Frontend Recognizes the New Icon**: Run the development docker and check if you can see your new data provider in the data provider drop down list when editing a project.
