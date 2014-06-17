### Kansalaisrajoite.fi wiki

* [[Asennusohjeet palvelimelle|Asennus-tuotantoserverille]]
* [[1. tiedote]] 

# Kehittäminen

Jos käytät vagranttia serverikoneena:

~~~bash
$ git clone https://github.com/spktklr/kansalaisrajoite
$ cp -R kansalaisrajoite/vagrant/* .
$ vagrant up \[port_guest\] \[port_host\]
$ vagrant ssh
    $ cd /vagrant/kansalaisrajoite/python
    $ python main.py --host "0.0.0.0" --debug [--port <port_guest>]
~~~

# TO DO

# muuta
- Email-laatikkoja: yllapito@kansalaisrajoite.fi, palvelu@kansalaisrajoite.fi

# testaus
- ~~rekisteröityminen~~
- ~~kirjautuminen~~
- ~~uloskirjautuminen~~
- ~~rajoitteiden selaaminen~~
- ~~rajoitteen lisääminen~~
- ~~rajoitteen kannattaminen~~
- ~~rajoitteen hyväksyntä~~
- ~~fb/tw jakaminen~~

# toiminnallisuuksia
- Rajoitteiden sivutus/lataaminen
- Rajoitteiden muokkaus ennen hyväksymistä
- Vahvistusjonossa olevat rajoitteet pitäisi pystyä merkkaamaan hylätyiksi
- Sähköpostinotifikaatio rajoitteen lähettäjälle kun rajoite on hyväksytty/hylätty
- ~~Ota yhteyttä contactform~~ DONE
- ~~Rajoitteeseen tulee tallentaa muuttumattomat tekijän nimi ja kunta perseilyn estämiseksi~~ DONE
- ~~Omien tietojen muokkaus~~ DONE

# tekstiä
- ~~FB-sivu~~
- ~~Tiedotteet~~

# release
- automaattinen some-postaus uusista rajoitteista
- ~~tuotantotietokanta~~ DONE
- ~~backupit~~ DONE
- ~~email-redirectit~~ DONE
- ~~ssl-certti~~ DONE
- ~~http->https pakotus~~ DONE
- ~~http headerit kuntoon: https://gist.github.com/plentz/6737338~~ DONE

# muita
- ~~Lisenssin valinta (Affero GPLv3?)~~ DONE