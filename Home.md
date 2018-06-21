Welcome to the Bears-Team-3 wiki!

1. [Intros](Introductions)
2. [Goals and Expectations](Goals-and-Expectations)
3. [Commitment and Availability](Commitment-and-Availability)
4. [Project Ideas](Project-Ideas)
5. [Contributing Conventions](Contributing)

# Frequently Asked Questions
## Ruby Installation? Help!
Of course. We suggest using [RVM](https://rvm.io/rvm/install) to manage your Ruby installation. If you're using a [Homebrew](https://brew.sh/) on Mac OS, this should be as easy as `brew install rvm`. On Linux, the installation instruction [here](https://rvm.io/rvm/install#installation) may help.

## Postgres Installation? Help!
If you're using [Homebrew](https://brew.sh/) on Mac OS:
1. `brew install postgres`
2. `initdb `brew --prefix`/var/postgres/data -E utf8`
3. `createdb`
4. `psql -h localhost`
5. `create role myapp with createdb login password 'password1';` (as seen in `database.yml`)
6. from `/backend`, `bundle install`
7. `rake db:setup`

You should now be able to successfully run the rails server using Postgres.

# Team Resources
* [Bears Team 3 Scrum Board](https://waffle.io/chingu-voyage5/Bears-Team-3)
* [Supported Non-Profits](https://docs.google.com/spreadsheets/d/1OqcjZBCdnpqJGUQAjvfQREdFmABUdldZdjKRtKnjcW0/edit?usp=sharing)