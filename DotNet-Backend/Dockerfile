FROM mcr.microsoft.com/dotnet/sdk:8.0

COPY appsettings*.json .

RUN dotnet publish -c Release -o /app/publish --no-restore


FROM mcr.microsoft.com/dotnet/aspnet:8.0

COPY . .

ENTRYPOINT ["dotnet", "API.dll"]