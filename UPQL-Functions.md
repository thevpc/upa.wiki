# UPQL functions
UPQL Functions are functions that can be used in UPQL Expressions in either Queries or Formulas.
# Predefined UPQL functions

| Function        | Description           |Examples           |
| ------------- |:-------------| :-------------| 
| `CurrentDate()`	| define a variable l of 12.5 mm |`CurrentDate()` |
| `CurrentTime()`	| define a variable l of 12.5 mm |`CurrentTime()`|
| `CurrentTimestamp()`	| define a variable l of 12.5 mm |`CurrentTimestamp()` |
| `CurrentUser()`	| define a variable l of 12.5 mm |`CurrentUser()` |
| `DatePart(DatePartType,Date)`	| retreives a part of the date. DatePartType can be TIME, DATE, YEAR, MONTH, MONTHNAME, DAYOFMONTH, DAYOFYEAR, DAYOFWEEK, DAYOFWEEKNAME, HOUR, MINUTE, SECOND, MILLISECOND, DAY, WEEK |`DatePart(YEAR,this.birthDate)` |
| `DateDiff(DatePartType,Date1,Date2)`	| difference in DateType between Date1 and Date2. DatePartType can be DATE, YEAR, MONTH, DAYOFMONTH, DAYOFYEAR, DAYOFWEEK, DAYOFWEEKNAME, HOUR, MINUTE, SECOND, MILLISECOND, DAY, WEEK|`DateDiff(MINUTE,this.startDate, this.endDate)` |
| `DateAdd(DatePartType,Count,Date)`	| add Count  DatePartType to Date |`DateAdd(DATE,3,this.lastName)` |
| `DateTrunc()`	|  truncate a datetime value to the specified unit (year, date,hour) of the date as integer |`DateTrunc(HOUR,this.date)` |
| `IsHierarchyDescendant(ancestor,child,entityName)`	| checks for a hierachical relation forhierachical Entity |`IsHierarchyDescendant(:someIdOfParent,this.id, FolderEntity)` |
| `Exp(Double)`	| math exp |`Exp(3)` |
| `Reminder(Double dividend,Double divisor)`	| dividend modulus divisor |`Reminder(5,2)` is 1|
| `Exp()`	| define a variable l of 12.5 mm |`Exp(this.name,'-',this.lastName)` |
| `Cast(exp,Type)`	| cast an expression to a type |`Cast(this.name,string)` |
| `Coalesce(...)`	| first non null value |`Coalesce(this.name,this.lastName,'any thing else if both null')` |
| `Concat(String ...)`	| concatenate one ou many strings |`Concat(this.name,'-',this.lastName)` |
| `D2V()`	| double to string |`D2V(12.05)` |
| `I2V()`	| integer to string |`I2V(12)` |


# Custom UPQL functions

Pleae note that Custom Functions are evaluated before issueing SQL to underlining SQL Subsystem (RDBMS)

Java :
```java
@Callback
public class AnyCallbackClass {

    @Function
    public double addThem(FunctionEvalContext c) {
        final Object[] args = c.getArguments();
        int a = ((Number) args[0]).intValue();
        int b = ((Number) args[1]).intValue();
        return a + b;
    }
}
```

UPQL :
```sql
Select addThem(:myVar,15)
```
