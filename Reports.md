# Reports

The reports on **Windows** (all versions) are currently inoperable; I will release a fix soon.

![Reports Screenshot](https://github.com/angela-d/resgen/wiki/images/report.png)

### For Linux and Mac users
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
