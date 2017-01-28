Sequences & formulas are a couple of concepts that helps generating values for Entity fields in UPA.
Sequences are generated values for incremental values, formulas for any other type of generated values.
#Sequences
Their trivial usage of Sequences is in IDs. Sequence ids are are implemented as auto increment primary keys. Sequences are defined using the simple @Sequence annotation.
``` java
@Entity
public class Customer {
 
    @Id @Sequence
    private int customerId;
}
``` 

In UPA, Sequences may be defined on non primary fields too. In such case formulas are evaluated on each insert,update or both. The following example enables revision increment on SequenceType.BOTH (insert and update) 

``` java
@Entity
public class Customer {
 
    @Id @Sequence(
    private int customerId;
    @Sequence(type=SequenceType.BOTH)
    private int revision;
 
}
``` 

UPA Sequences can also be defined not only on ordinal types (integer) but also on strings. The following example defines the invoice id as a concatenation of the year and a sequential value to allow partial sequencing as follows : 2012/01, 2012/02 ...2012/56,2013/01,2013/02 ... 

``` java

@Entity
public class Invoice {
 
    @Sequence(format = "{datepart(year,currentDate())}/{#}",initialValue=1,allocationSize=1)
    private invoiceId invoiceId;
}
``` 

UPA Sequences can also be defined locally bound to a dynamic group. Think of InvoiceDetail rows numbered 1 to max for each Invoice. 
``` java

@Entity(path = "Tutorial/Sell")
public class InvoiceDetail {
 
    @Id
    private String invoiceId;
    @Id
    @Sequence(group = "{invoiceId}")
    private int position;
}
``` 

# Formulas

Formulas are general purpose auto evaluated fields. 

``` java

@Entity
public class Customer {
 
    @Formula("concat(this.firstName,' ',this.lastName)")
    private String fullName;
}
``` 

Formulas can be stored, live or compiled. Stored formulas are evaluated on insert/update and stored to a column. Live formulas are never stored. They are evaluated on retrieval. Compiled formulas are stored as database views if supported The following example helps storing totalTaxFree on each insert/Update. While totalTaxFreeLive will be evaluated on each Select but never stored 

``` java
@Entity
public class Invoice {
 
    @Formula(value="Coalesce((Select Sum(x.priceTaxFree) From InvoiceDetail x Where x.invoiceId=this.invoiceId),0)")
    double totalTaxFree;
 
    @Formula(type=FormulaType.LIVE, value="Coalesce((Select Sum(x.priceTaxFree) From InvoiceDetail x Where x.invoiceId=this.invoiceId),0)")
    double totalTaxFreeLive;
}
``` 
