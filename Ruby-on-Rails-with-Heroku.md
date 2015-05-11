

# Ruby on Rails with Heroku
These are the basic steps needed to get up to speed with development. 

### Requirements
[Ruby 2.1.5](https://www.ruby-lang.org/en/documentation/installation/) (Stable across most platforms and gems)   
[SourceTree](http://www.sourcetreeapp.com/) (Version Control for Mac or Windows)   
[GitFlow](https://github.com/nvie/gitflow/wiki/Installation) (Version Control for Linux or Ubuntu)   
[Postgre SQL](https://devcenter.heroku.com/articles/heroku-postgresql#local-setup) (Heroku doesn't support sqlit3)   
[Cucumber] (https://github.com/cucumber/cucumber-rails) (cucumber testing)   
[Rspec] (https://github.com/rspec/rspec-rails) (rspec testing)    
[Heroku] (https://github.com/jonibatista/ballin-brain/wiki/Heroku) (setting up a heroku app)
### Setup Environment in Windows
1. [RailsInstaller](http://railsinstaller.org/en)


### Setup Environment in Ubuntu 14.04LTS
1. [Install Git](http://git-scm.com/book/en/v2/Getting-Started-Installing-Git)   
`$ sudo apt-get install git-core`

2. [Install Git Flow](http://danielkummer.github.io/git-flow-cheatsheet/)   
`$ sudo apt-get install git-flow `

3. [Install Ruby on Rails using RVM](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-on-ubuntu-12-04-lts-precise-pangolin-with-rvm)  
```  
$ sudo apt-get update     
$ sudo apt-get install curl
$ command curl -sSL https://rvm.io/mpapis.asc | gpg --import
$ \curl -L https://get.rvm.io | bash -s stable    
```
Close and open a new terminal   
```
$ source ~/.rvm/scripts/rvm   
$ rvm requirements     
$ rvm install 2.1.5 
$ rvm use ruby 2.1.5   
$ rvm rubygems current    
$ gem install rails   
$ gem install cucumber
$ gem install rspec-rails
$ sudo apt-get install -y nodejs
```

4. [Set up PostgreSQL](https://gorails.com/setup/ubuntu/14.10)     
```no-highlight   
$ sudo sh -c "echo 'deb http://apt.postgresql.org/pub/repos/apt/ precise-pgdg main' > /etc/apt/sources.list.d/pgdg.list"
$ wget --quiet -O - http://apt.postgresql.org/pub/repos/apt/ACCC4CF8.asc | sudo apt-key add -
$ sudo apt-get update
$ sudo apt-get install postgresql-common
$ sudo apt-get install postgresql-9.3 libpq-dev  
```
The postgres installation doesn't setup a user for you, so you'll need to follow these steps to create a user with permission to create databases. Feel free to replace chris with your username.
```
$ sudo -u postgres psql
$ create user chris;
$ alter user chris superuser;
$ create database my_database_development;
$ \q
```
### Get Your Git Repo Going
1.[Clone the repository in desire location](https://help.github.com/articles/generating-ssh-keys/#platform-linux)    
`$ git clone https://github.com/your-github-repo.git` or `$ git clone git@github.com:username/your-github-repo.git`  

OR   
2. [Create a Git Repo](http://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository)    
```
$ git init
$ git add *.c
$ git add LICENSE
$ git commit -m 'initial project version' 
```


###Get your Heroku App Going 
1. Login to heroku   
`$ heroku login`

2. [Create your App locally and push to Heroku](https://github.com/jonibatista/ballin-brain/wiki/Heroku)
```
# Creating a new application at Heroku called myapp
$ heroku apps:create myapp

# push app to heroku
$ git push heroku master

```
OR   
3. [Create your App at Heroku and then clone it locally](https://devcenter.heroku.com/articles/git-clone-heroku-app)   
```
# Add to an existing heroku app
$ heroku git:remote -a app-name
```

###[Get your Ruby on Rails App Going(Locally)](https://devcenter.heroku.com/articles/getting-started-with-rails4#local-workstation-setup)    
```
#double check you got the latest rails version   
$ gem install rails --no-ri --no-rdoc

# create a new app
$ rails new myapp --database=postgresql

# Go into the folder
$ cd myapp

# Run the bundle
$ bundle install

#Run any migrations
$ rake db:migrate

#Run server
$ rails s

#Open your Browser
Got to http://localhost:3000/

[WARNING]: If you get an error, double check that your pg local database name matches what is in config/application.yml 
```  

###[Get your Ruby on Rails App Going(On Heroku)](https://devcenter.heroku.com/articles/getting-started-with-rails4#local-workstation-setup)

1. To enable Heroku's integration gem, add the following line to your Gemfile    
`gem 'rails_12factor', group: :production`

2. Rails 4 No longer creates a welcome page. Create a controller
`$ rails generate controller welcome`    
3. Create a simple index page in `app/views/welcome/index.html.erb`
```
<h2>Hello World</h2>
<p>
  The time is now: <%= Time.now %>
</p>
```
4. Add a root to your app in the `config/routes.rb`    
` root 'welcome#index'`   
5. Set up for deployment
```
#Rerun bundle install
$ bundle install

#Rerun migrations
$ rake db:migration

# add all into the git repo
$ git add --all

# make your first commit
$ git commit -m 'initial commit'

# push your app to git 
$ git push

# push your app to heroku
$ git push heroku master

# run migrations
$ heroku run rake db:migrate 

#verify everything went well
$ heroku open
```

###Create a Develop Branch
```
git checkout master
git checkout develop

```

###[If you are going to use GitFlow](https://github.com/nvie/gitflow/wiki/Command-Line-Arguments)
```
git flow init -d
git flow feature start[-F]<name>[<base>]
git flow feature finish[-Fkr]
```   

