FROM oven/bun:1-slim

WORKDIR /app

COPY server.ts .

# Create mount point directories
RUN mkdir -p /portal /exchange

# Install zip for folder download feature
RUN apt-get update && apt-get install -y zip --no-install-recommends && rm -rf /var/lib/apt/lists/*

EXPOSE 8080

CMD ["bun", "run", "server.ts"]
