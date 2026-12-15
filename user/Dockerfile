# best practices 
FROM node:24.24.0-alpine3.24 AS builder 
# create /app  directory and move inside /app
WORKDIR /app
COPY package.json *.js ./
# COPY server.js ./
# in this stage /app dir creates node_modules 
RUN npm install 


FROM node:24.24.0-alpine3.24
WORKDIR /app
EXPOSE 8080
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app
# user_name: group_name
COPY --from=builder /app /app 
USER roboshop
CMD ["node" , "server.js"]



# FROM node:24.23.0
# EXPOSE 8080
# # create /app  directory and move inside /app

# WORKDIR /app
# COPY package.json ./
# COPY server.js ./
# RUN npm install 
# ENV MONGO_URL="mongodb://mongodb:27017/catalogue" \
#     REDIS_URL="redis://redis:6379"
# CMD ["node" , "server.js"]