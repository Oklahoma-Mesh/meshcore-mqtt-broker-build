FROM node:22-bookworm
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
# Compile to dist/ and run upstream's tests, so an image that fails either is never pushed.
RUN npm run build && npm test
ENV NODE_ENV=production
EXPOSE 8883
# node directly, not npm: the container's stop signal then reaches the broker, which saves its state.
CMD ["node","dist/server.js"]
