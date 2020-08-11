Welcome to the test wiki!
[internal-ref] ddd


[[Intro.md|internal-ref]](Intro.md)


# Refactor Fiscozen


## Obiettivo
* Avere un dizionario ordinato sui modelli
* Organizzare le informazioni perché hanno impatti anche sulla UI
* Semplificare la fase di analisi dei dati
* Rimuovere i campi json difficili da interrogare e debuggare
* Altro?

## Aree di competenza
Si riconoscono alcune aree omogenee dei dati che vengono raccolti su Fiscozen

* Adempimenti: tutte le informazioni dell'utente che dev
* Affiliazione: informazioni relative all'origine dell'adesione di un utente
* Banche dati: tutti i dati degli utenti che vengono scaricati da siti esterni (AgE, INPS...)
* CRM: tutte le comunicazioni con l'utente, e le attività compiute dal backend
* Flussi: raggruppano tutti i movimenti economici dell'utente (fatturazione, spese, detrazioni...)
* Patrimonio: tutto quello che è in possesso dell'utente
* Premium: servizi offerti da Fiscozen
* Profilo utente: tutte le informazioni relative all'utente



## Adempimenti

Area di tutte le comunicazioni/informazioni che l'utente deve compiere (l'obiettivo ultimo è arrivare alla dichiarazione dei redditi)

###### modelli generici
* STSTtransmission
* STSTransmittedInvoice
* Duty
* F24
* F24ActiveRepentanceInterest
* F24ActiveRepentanceSanction
* Fulfillment
* ImportEntratelF24
* UserFulfillment

###### dichiarazione dei redditi
* taxdeclaration [gestisce poche info generiche sulla dichiarazione]
* usertaxdeclaration [la tabella principale - contiene: risposte al questionario, conferme operatori, stati mida, LM35, alcuni campi RC
* usertaxdeclarationcreditrow [crediti risultanti dall'anno precedente]
* usertaxdeclarationdownpaymentrow [acconti versati]
* quadrorwrow [righe Quadro RW della dichiarazione]
* usertaxdeclarationquadrorl [quadro RL della dichiarazione]
* creditrule [
* downpaymentrule
* tdthousand [informazioni 2-5-8x1000]

### Modifiche

##### struttura generale

```python
class UserTaxDeclaration:
	user
	year
	instance = GenericForeignKey()

class UserTaxDeclaration2020:
	user_tax_declaration
	row1
	row2
    ...

UserTaxDeclaration2020
- user_tax_declaration
- row1
- ...
```

* pro: semplice nel concetto, nelle query
* contro: GenericForeignKey!

### possibilità 2
UserTaxDeclaration
- user
- year
- data: JSONField
```js
{
  'RP': '',
}
```





###### UserOtherIncomeDetail

* esplodere json in campi
* rimuovere json?
* modificare interfaccia di inserimento (backoffice/src/tax_declaration/TaxDeclarationOtherIncomeDetailModal.vue)



## Affiliazione


## Banche dati

## CRM

## Flussi

## Patrimonio

## Premium

## Profilo utente


## Modelli


###### Modello User
- rimuovere in un profilo dedicato tutte le informazioni societarie (così gli utenti LEAD non li hanno)
- rimuovere
- 

User
- username
- email
- password
- date_joined (== a django? o come)

- tos_accepted_ts: ultimo tos accettato? non c'è la versione?


UserPayment
- 


UserFlags
sono le feature flags dell'utente

UserFamily (unione FamilyMember + TdFamily)


CRM
- 

API:
- richiesta di una parte dei dati
  api/v1/users/:id:?fields=address,
  api/v1/users/:id?fields=all
  api/v1/users/:id?fields=address,
  api/v1/users/?filters=&ordering=&fields=first_name,last_name


api/v1/users
{
  filters: {},
  ordering: [],
  fields: []
}


api/v1/users/:id/address
api/v1/users/:id/payments
api/v1/users/:id/address


backend:
- modelli
frontoffice
- 
backoffice



## Dichiarazione dei redditi

### possibilità 1

~ UserTaxDeclaration
- user
- year
- instance (GenericForeignKey)

UserTaxDeclaration2020
- user_tax_declaration
- row1
- ...

UserTaxDeclaration2020
- user_tax_declaration
- row1
- ...

* pro: semplice nel concetto, nelle query
* contro: GenericForeignKey!

### possibilità 2
UserTaxDeclaration
- user
- year
- data: JSONField
{
  'RP': '',
}
# pro: molto flessibile, compatto nei dati
# contro: query json (cast essenzialmente)




