It's 2021 and a lot of the Xpress exports are giving us a record per election type...

This significantly slows down imports in large councils, so here's how I'm dealing with it. 

I'm using [miller](https://github.com/johnkerl/miller) but I'm sure these commands can be adapted to csvkit, xsv, rows, awk, q etc. 

Check the csv and get it's length:

```shell
$ mlr --csv check Democracy_Club__06May2021.CSV && wc -l Democracy_Club__06May2021.CSV
691117 Democracy_Club__06May2021.CSV
```

Look at how it's broken down 
```shell
mlr --itsv --opprint --barred count-distinct -f ElectionType Democracy_Club__06May2021.CSV

+-------------------------------+--------+
| ElectionType                  | count  |
+-------------------------------+--------+
| Police and Crime Commissioner | 247457 |
| County                        | 247456 |
| Parish                        | 196203 |
+-------------------------------+--------+
```

Pick one of the `ElectionTypes` to filter on:
```
mlr --csv filter '$ElectionType=="County"' Democracy_Club__06May2021.CSV > durham_deduped.csv
```

Finally check if there are any uprns in the original file that aren't in the new one:

```



 --itsv --opprint --barred count-distinct -f ElectionType Durham\ County
Durham County/     Durham County.zip  
will@xps-15:~/Downloads$
mlr --itsv --opprint --barred count-distinct -f ElectionType Durham\ County/Democracy_Club__06May2021.CSV 
mlr: syntax error: unwrapped double quote at line 128.
will@xps-15:~/Downloads$
mlr --icsv --opprint --barred count-distinct -f ElectionType Durham\ County/Democracy_Club__06May2021.CSV 
+-------------------------------+--------+
| ElectionType                  | count  |
+-------------------------------+--------+
| Police and Crime Commissioner | 247457 |
| County                        | 247456 |
| Parish                        | 196203 |
+-------------------------------+--------+
will@xps-15:~/Downloads$
mlr --csv filter '$ElectionType=="County"' Durham\ County/Democracy_Club__06May2021.CSV > Durham\ County/durham_deduped.csv
will@xps-15:~/Downloads$

ElectionDate=06/05/2021,ElectionType=Police and Crime Commissioner,ElectoralArea=PCC Voting Area,Contested=Unknown,Property_URN=10001011723,AddressLine1=Swallow Lodge,AddressLine2=Toll House Road,AddressLine3=Crossgate Moor,AddressLine4=Durham,AddressLine5=,Addressline6=DH1 4HU,Post_Code=DH1 4HU,Polling_Place_District_Reference=DFA,Polling_Place_Id=53197,Polling_Place_Name=St Johns Church Hall (Nevilles Cross),Polling_Place_Address_1=Crossgate Peth,Polling_Place_Address_2=,Polling_Place_Address_3=Nevilles Cross,Polling_Place_Address_4=,Polling_Place_Postcode=DH1 4DU,Polling_Place_Easting=426269,Polling_Place_Northing=541941,Polling_Place_UPRN=
will@xps-15:~/Downloads$
mlr --icsv --oxtab join -f 'Durham County/durham_deduped.csv' -r Property_URN -l Property_URN -j Property_URN --np --ur Durham\ County/Democracy_Club__06May2021.CSV 
