### Section 1.1.1

##### 1) Which website hosts the Ruby gem for Ruby on Rails?

[Ruby Gems](https://rubygems.org/)

##### 2) What is the current version number of Rails?

[5.2.1](https://rubygems.org/gems/rails)

##### 3) As of this moment, how many total times has Ruby on Rails been downloaded?

[139.914.213](https://rubygems.org/gems/rails/versions/5.2.1)

### Section 1.3.2

##### 1) According to the default Rails page, what is the version of Ruby on your system?

`2.5.1`

##### 2) What is the version of Rails? Confirm that it matches the version installed in Listing 1.1.

`5.1.6`, It doesn't match. Because the version specified on the book isn't the latest one.

### Section 1.3.4

##### 1) Change the content of the hello action in Listing 1.7 to read “hola, mundo!” instead of “hello, world!”.

`app/controllers/application_controller.rb`
```
class ApplicationController < ActionController::Base
  protect_from_forgery with: :exception

  def hello
    render html: "hola, mundo!"
  end
end
```

`config/routes.rb`
```
Rails.application.routes.draw do
  # For details on the DSL available within this file, see http://guides.rubyonrails.org/routing.html
  root 'application#hello'
end
```

##### 2) Show that Rails supports non-ASCII characters by including an inverted exclamation point, as in “¡Hola, mundo!” (Figure 1.16).19 To get a ¡ character on a Mac, you can use Option-1; otherwise, you can always copy-and-paste the character into your editor.

`app/controllers/application_controller.rb`
```
class ApplicationController < ActionController::Base
  protect_from_forgery with: :exception

  def hello
    render html: "¡Hola, mundo!"
  end
end
```

##### 3) By following the example of the hello action in Listing 1.7, add a second action called goodbye that renders the text “goodbye, world!”. Edit the routes file from Listing 1.9 so that the root route goes to goodbye instead of to hello (Figure 1.17).

`app/controllers/application_controller.rb`
```
class ApplicationController < ActionController::Base
  protect_from_forgery with: :exception

  def hello
    render html: "¡Hola, mundo!"
  end

  def goodbye
    render html: "goodbye, world!"
  end
end
```

`config/routes.rb`
```
Rails.application.routes.draw do
  # For details on the DSL available within this file, see http://guides.rubyonrails.org/routing.html
  root 'application#goodbye'
end
```

### Section 1.5.3

##### 1) By making the same change as in Section 1.3.4.1, arrange for your production app to display “hola, mundo!”.

`curl https://peaceful-shore-90004.herokuapp.com/`

```
Hola, mundo!
```

##### 2) As in Section 1.3.4.1, arrange for the root route to display the result of the goodbye action. When deploying, confirm that you can omit master in the Git push, as in git push heroku.

`curl https://peaceful-shore-90004.herokuapp.com/`

```
goodbye, world!
```

When I try to omit master I get this message:

```
fatal: The current branch master has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream heroku master
```

### Section 1.5.4

##### 1) Run heroku help to see a list of Heroku commands. What is the command to display logs for an app?

`heroku logs`

```
logs            display recent log output
```

##### 2) Use the command identified in the previous exercise to inspect the activity on your application. What was the most recent event? (This command is often useful when debugging production apps.)

```
2018-08-15T10:23:19.262218+00:00 app[web.1]: I, [2018-08-15T10:23:19.262106 #4]  INFO -- : [523bddf8-1be6-43f6-83e9-68a9a201f353] Started GET "/" for 186.212.29.227 at 2018-08-15 10:23:19 +0000
2018-08-15T10:23:19.263124+00:00 app[web.1]: I, [2018-08-15T10:23:19.263049 #4]  INFO -- : [523bddf8-1be6-43f6-83e9-68a9a201f353] Processing by ApplicationController#goodbye as */*
2018-08-15T10:23:19.263757+00:00 app[web.1]: I, [2018-08-15T10:23:19.263691 #4]  INFO -- : [523bddf8-1be6-43f6-83e9-68a9a201f353]   Rendering html template
2018-08-15T10:23:19.263921+00:00 app[web.1]: I, [2018-08-15T10:23:19.263861 #4]  INFO -- : [523bddf8-1be6-43f6-83e9-68a9a201f353]   Rendered html template (0.0ms)
2018-08-15T10:23:19.264180+00:00 app[web.1]: I, [2018-08-15T10:23:19.264114 #4]  INFO -- : [523bddf8-1be6-43f6-83e9-68a9a201f353] Completed 200 OK in 1ms (Views: 0.5ms)
```