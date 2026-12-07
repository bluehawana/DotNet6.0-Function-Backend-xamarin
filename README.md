# Coin price fetcher (Azure Functions)

An Azure Functions app (.NET 6, C#) with one timer-triggered function, `FetchPrices`, that runs every 5 minutes. It fetches the top 100 coins by market cap from the CoinGecko API, saves each coin to Azure Cosmos DB and pushes the full price list to clients through Azure SignalR Service. The repository name indicates it was the backend for a Xamarin mobile app (not included here).

## How it works

- Timer trigger: `0 */5 * * * *` (every 5 minutes)
- Source: `https://api.coingecko.com/api/v3/coins/markets` (USD, top 100)
- Cosmos DB output binding: database `CoinPricesDB`, collection `CoinPrices`
- SignalR output binding: hub `CoinPrices`, target `updated`

Each stored item has `id`, `symbol`, `image`, `current_price`, `market_cap_rank` and `price_change_percentage_24h`.

## Configuration

Set these app settings (in `local.settings.json` locally, or in the Function App configuration in Azure):

- `CosmosDBConnection`: Cosmos DB connection string
- `AzureSignalRConnectionString`: Azure SignalR Service connection string
- `AzureWebJobsStorage`: storage account used by the Functions runtime

## Running it

Requirements: .NET 6 SDK and Azure Functions Core Tools v4.

```bash
func start
```

To deploy, publish the project to a Function App from Visual Studio, VS Code or `func azure functionapp publish <app-name>`.
