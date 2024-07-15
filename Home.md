[Active Record and PostgreSQL](https://guides.rubyonrails.org/active_record_postgresql.html)

Here are some steps to reset a PostgreSQL database on Heroku:

Run heroku restart

Run heroku pg:reset DATABASE

Run heroku run rake db:migrate

Run heroku run rake db:seed if there is a seed 

