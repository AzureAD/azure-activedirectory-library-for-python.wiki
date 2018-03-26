Before using ADAL you will have to [register you applications](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#application-registration) with Azure AD. 

Azure AD currently supports several kinds of applications, depending on type of users they target:

- Azure AD v1 applications, let users sign-in with their work and school account use [ADAL libraries](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-authentication-libraries#client-libraries) and need to be registered in the Azure portal ([https://portal.azure.com](https://portal.azure.com/)). If you are not familiar with v1 application registration, you might want to read: [Integrating applications with Azure Active Directory](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-integrating-applications)

- Azure AD v2 application lets users sign-in with their work and school accounts or their personal accounts. Use [MSAL libraries](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-authentication-libraries#v20-client-libraries-msal), which is not currently available in Python though.

The picture below shows in which case you want to use ADAL: when you want the users of the application to sign-in with Azure AD (work and school accounts), or Active Directory FederationServices ([ADFS](https://docs.microsoft.com/en-us/windows-server/identity/active-directory-federation-services))

![image](https://user-images.githubusercontent.com/13203188/36092844-130ebef6-0fe9-11e8-9b38-c54fba3305f6.png)

Note that the application registration is different depending on if you are registering a public client application (Mobile / Desktop app), or a Confidential client application (Web App / Web API / daemon application).
