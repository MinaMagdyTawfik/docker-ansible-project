FROM node:18   AS builder

COPY package*.json ./

RUN npm install package.json &&\ 
    npm install package-lock.json 



FROM nginx:alpine

COPY --from=builder . /usr/share/nginx/html

COPY nginx.conf .

CMD ["npm", "start"]


