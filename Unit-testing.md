Tests are available for a growing number of methods. I've found PHPUnit to be a pain in the ass to get running with MAMP (at least on OSX Mavericks). Here are the steps for Vagrant + OSX Mavericks:

### Running Tests

1. Follow the setup steps for [Varying Vagrant Vagrants](https://github.com/10up/varying-vagrant-vagrants). If you're having trouble I recommend starting 100% fresh (uninstall and delete everything including VirtualBox). For this walk-through I'm going to assume that you have the `vagrant-local` directory inside of `~/Sites`.
2. If you have trouble running `vagrant up` try the following combo:

  ```
  $ sudo /Library/StartupItems/VirtualBox/VirtualBox restart
  $ vagrant up
  ```

3. Once Vagrant is up, you should be able to go to `http://vvv.dev` and see the start page.
4. Let's confirm that PHPUnit is happy. Navigate to the `wordpress-develop` directory and run WordPress tests:

  ```
  $ cd ~/Sites/vagrant-local/www/wordpress-develop
  $ phpunit
  ```

5. You should see a bunch of gobbledygook across your screen (the whole process will take about 3 mins.); but we should see that WordPress is testing successfully. Hurrah! For more info, check out the [Codex docs on Automated Testing](http://make.wordpress.org/core/handbook/automated-testing/).
6. Navigate to the `www` directory and download Timber:

  ```
  $ cd ~/Sites/vagrant-local/www
  $ git clone git@github.com:jarednova/timber.git
  ```

7. navigate to the timber folder and install dependencies:

  ```
  $ cd ~/Sites/vagrant-local/www/timber
  $ composer install
  ```
8. Then run the same `PHPUnit` command:

  ```
  $ phpunit
  ```

### Writing tests

Now we get to the good stuff. You can add tests to the `timber/tests` directory. Any new features should be covered by tests. You can be a hero and help write tests for existing methods and functionality.