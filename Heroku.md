# Heroku

To use cmake with Heroku, you need to add it to your buildpack. First, make sure you're using a multi buildpack:

        heroku buildpacks:set https://github.com/ddollar/heroku-buildpack-multi.git --app $APP

Then create `.buildpacks` with these two lines:

        https://github.com/brave/heroku-cmake-buildpack.git
        https://github.com/heroku/heroku-buildpack-nodejs.git