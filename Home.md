# For Setting up docker for postgres
1. docker pull postgres
2. docker run -p 5432:5432 -d -e POSTGRES_PASSWORD=postgres -e POSTGRES_USER=postgres -e POSTGRES_DB=go_movies  postgres
3. docker cp ./go_movies.sql 39f:/go_movies.sql
4. docker exec -it 39f psql -U postgres -a go_movies -f /go_movies.sql
5. docker exec -it 39f psql -U postgres go_movies