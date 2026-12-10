---
hidden: true
tags: [Reviewed]
---

### Legge til innstillingene i appsettings.json

1. [Hent den hemmelige nøkkelen din fra Nets.](https://developer.nexigroup.com/nexi-checkout/en-EU/docs/access-your-integration-keys/)
Pass på at du bruker testnøkkelen under utvikling.
2. Gjør appen klar til å bruke Azure Key Vault som konfigurasjonskilde, hvis du ikke har gjort det allerede. Se [Hemmeligheter]({{< relref "/altinn-studio/v9/develop-a-service/reference/configuration/secrets" >}}).
3. Legg til den hemmelige nøkkelen din i Key Vault med variabelnavnet `NetsPaymentSettings--SecretApiKey`. Da overstyrer den `SecretApiKey` i `appsettings.json`.
4. Legg til `NetsPaymentSettings` i `appsettings.json`.

    {{< code-title >}}
    App/appsettings.json
    {{< /code-title >}}

    ```json
    {
      "NetsPaymentSettings": 
      {
        "SecretApiKey": "In keyvault",
        "BaseUrl": "https://test.api.dibspayment.eu/",
        "TermsUrl": "https://www.yourwebsite.com/terms",
        "ShowOrderSummary": true,
        "ShowMerchantName": true,
        "MerchantHandlesConsumerData": true,
        "PaymentMethodsConfiguration": [
          { "Name": "Visa", "Enabled": true },
          { "Name": "MasterCard", "Enabled": true }
        ]
      }
    }
    ```
    - Husk å sette riktig `BaseUrl` i `appsettings.Production.json`. Eksempelet over bruker URL-en til test-API-et.
    - Feltet `MerchantHandlesConsumerData` er frivillig og styrer om du skal sende med detaljer om betaleren, eller om betaleren fyller dem ut på betalingssiden til Nets Easy.
    - PaymentMethodsConfiguration fungerer som beskrevet i [dokumentasjonen til Nets](https://developer.nexigroup.com/nexi-checkout/en-EU/api/payment-v1/#v1-payments-post-body-paymentmethodsconfiguration-name).
5. Når du kjører appen lokalt, kan du legge inn `SecretApiKey` med [user secrets](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets).
   ```
   dotnet user-secrets init
   dotnet user-secrets set "NetsPaymentSettings:SecretApiKey" "test-secret-key-used-for-documentation"
   ```
