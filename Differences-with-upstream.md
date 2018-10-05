This fork has some difference with upstream 

- no `jquery-ui-rails` dependency: only jQuery UI datepicker is used by Plutus report views. I doubt everyone will need it, so I removed the dependency and associated assets, initialization js and replaced the jQuery UI datepicker with HTML5 date input field.
- works with rails 5: because of changes in jquery-ui-rails (starting from v5 I think) file arrangement, upstream gem gives asset pipeline error
- implements some of the PR: as the original PR was posted to upstream I had to copy the code here and commit. I did add the link back to the original PR for credit and reference