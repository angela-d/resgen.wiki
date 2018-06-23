# Job Application Reports

![Reports Screenshot](https://github.com/angela-d/resgen/wiki/images/report.png)

Easily track your progress when applying to jobs by seeing exactly how many positions you've applied to within a particular threshold.

There are currently 3 types of reports available:
- Weekly
- Monthly
- Yearly

**Weekly** reports will list all applied to jobs within the past 7 (seven) days.

Command:
```ruby
ruby resgen week
```
**Monthly** reports will detail all jobs applied to within the current calendar month (ie. all of June)

Command:
```ruby
ruby resgen month
```
**Yearly** reports will detail all jobs applied to within the current calendar year (ie. all of 2018)

Command:
```ruby
ruby resgen year
```
The report output attempts to detect your terminal window size and will stack the columns according to how much room there is on the screen.  If the output looks 'cut off,' expand your terminal window to full size.

If you prefer reviewing spreadsheets opposed to column-ized data, the spreadsheet this information is extracted from can be found in your `appliedir` location.
