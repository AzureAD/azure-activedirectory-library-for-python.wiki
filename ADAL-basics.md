ADAL Python enables developers of Python applications to acquire [tokens](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#security-token) in order to call secured Web APIs. These Web APIs can be the [Microsoft Graph](https://graph.microsoft.io), or 3rd party Web APIs.


### ADAL Python supports multiple application architectures

- [Native clients](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#native-client) (mobile/desktop applications) authentication and calling a Web API in the name of the user. Acquiring tokens for native clients falls under public client flows which do not have an application secret since they cannot be stored securely on native clients.
- [Web clients](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#web-client) (Web Apps/Web APIs/Daemons) authentication and calling a Web API in the name of a user, or without a user.  Acquiring tokens for web clients and services falls under the confidential client flows which require application credentials.

Before using ADAL Python, you will need to [register your application](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-integrating-applications) on the Azure Portal.

### Installation

Follow these steps based on your platform for a smooth installation:

* For Windows and macOS

  Upgrade to the latest pip (8.1.2 as of June 2016) and run `pip install adal`.

* For Linux

  Upgrade to the latest pip (8.1.2 as of June 2016).

  You'll need a C compiler, libffi + its development headers, and openssl + its development headers.
  Next, Run `pip install adal`.

* To install from source:

  Upgrade to the latest pip (8.1.2 as of June 2016).

  ADAL depends on the 'cryptography' package to support certificates. Refer to [cryptography installation](https://cryptography.io/en/latest/installation/).
  For more context, refer this [stackoverflow thread](http://stackoverflow.com/questions/22073516/failed-to-install-python-cryptography-package-with-pip-and-setup-py). To avoid dealing with compilation errors from cryptography, first run `pip install cryptography` to use statically-linked wheels.

  Next, run `python setup.py install`

### Http tracing/proxy
If you need to bypass self-signed certificates, turn on the environment variable of `ADAL_PYTHON_SSL_NO_VERIFY`

### Usage

Here are the steps to get started with ADAL Python:

1. Include ADAL module and initialize the AuthenticationContext.

    ```python
    from adal import AuthenticationContext

    auth_context = AuthenticationContext("https://login.microsoftonline.com/contoso.onmicrosoft.com", api_version=None)
    ```

2. Use the authentication context instance to acquire tokens. ADAL Python provides different methods to acquire tokens based on your application type. Refer the [acquire tokens](Acquire-tokens) section for the appropriate method for your implementation.

3. Use the acquired token as a bearer token in the call to the web API.

    ```python
    SESSION = requests.Session()
    token_response = auth_context.acquire_token_with_authorization_code(...)
    SESSION.headers.update({'Authorization': "Bearer" + token_response['accessToken']})
    SESSION.get(api_endpoint).json()
    ```

You can also refer this full [sample of a web app](https://github.com/Azure-Samples/active-directory-python-webapp-graphapi) using ADAL Python to authenticate users and get tokens for the [MS Graph](https://graph.microsoft.io/) API.

