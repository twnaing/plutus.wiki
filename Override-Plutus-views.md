Create `plutus` folder under `views` folder and override as necessary.

```
views
|- ...
|- plutus
   |- accounts
   |  |- index.html.{erb|haml|slim}
   |- entries
   |  |- index.html.{erb|haml|slim}
   |- reports
      |- _account.html.{erb|haml|slim}
      |- balance_sheet.html.{erb|haml|slim}
      |- income_statement.{erb|haml|slim}
```

You should copy the gem's view as a starter.

https://github.com/twnaing/plutus/blob/master/app/views/plutus/accounts/index.html.erb
https://github.com/twnaing/plutus/blob/master/app/views/plutus/entries/index.html.erb
https://github.com/twnaing/plutus/blob/master/app/views/plutus/reports/_account.html.erb
https://github.com/twnaing/plutus/blob/master/app/views/plutus/reports/balance_sheet.html.erb
https://github.com/twnaing/plutus/blob/master/app/views/plutus/reports/income_statement.html.erb

This will be easier when the gem has the view generator (something like `rails g plutus:views`)