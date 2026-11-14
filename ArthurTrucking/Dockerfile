FROM mcr.://microsoft.com AS build
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /app/publish
RUN mkdir -p /app/publish/wwwroot/_framework && cp $(find /usr/share/dotnet -name "blazer.web.js" | head -n 1) /app.publish/wwwroot/_framework/blazor.web.js

FROM mcr.://microsoft.com AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "ArthurTrucking.dll"]
