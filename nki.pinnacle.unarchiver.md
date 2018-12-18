## Notes on nki.pinnacle.unarchiver

- we weten via de sql query wat mrn en upi is. Nu zoeken we via de divas patient ini het Pinnacle adres via PatientUrl=[Pinnacle-clinic]:mrn:Patient_#####. Echter, we zijn op zoek naar een directere methode om mrn/upi en pinnacle adres te koppelen, want in de patient ini file staan meerdere addressen als er onder 1 mrn meerdere upis zijn. De directe methode gaat via de quirt tabel fielddsc.dbf. In deze tabel staat mrn, upi, plan_name, trial_name, beam_numer, beam_name, treatmentsite, en het pinnacle adres via Institute, mount, patientnummer.  

Issues met zoeken via ini file:
- Soms begint de patient foldernaam in het Pinnacle adres in de ini file met een kleine letter, maar staat in het werkelijke adres geen kleine maar een grote letter. Bijv. PatientUrl=[Pinnacle-clinic]:12345678:patient_12345.patient en het adres is dan ...Institution6/Mount_0/Patient_12345

Zaken om op te letten wanneer je niet gebruikt maakt van divas patient inis en de plannen wilt gebruiken voor een batch run met klinisch data: 
- Is het plan ooit klinisch gebruikt? (Komt het plan voor in Mosaiq? Zijn er epid beelden?)
- je moet zelf een lpdb file samenstellen -> zie andere wiki (link?). 

