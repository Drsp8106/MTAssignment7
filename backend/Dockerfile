FROM node:18-alpine

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm install

COPY . .

# Directory for the SQLite database file
RUN mkdir -p /app/data

ENV PORT=5000
EXPOSE 5000

CMD ["npm", "start"]
