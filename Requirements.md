Simulate a network grid, composed of multiple cell (closely mimicking a real one) with the objective of limit the ingress of energy from non clean sources, and maximizing the usage of local produced one. As the need to create a Smart Grid to manage distributed energy resources is quite expensive, or many year long to came, and you already have localized production of energy.

We need to be able to connect the major power user in a house (shower / heating / boiler / oven), and maybe a few outlet connected with regular high power usage (kettle ?)

# Ringsend
https://dublininquirer.com/2022/01/12/ringsend-and-irishtown-chosen-as-city-s-first-decarbonising-zone/

https://www.codema.ie/sec/meet-the-secs/dublin-city-secs/

http://www.newsfour.ie/2020/05/ecology-i-mission-accomplished/

https://www.seai.ie/case-studies/the-fair-play-cafe/

https://www.codema.ie/images/uploads/docs/RISEC_Case_Study_Final.pdf

# DSS
https://www.epri.com/pages/sa/opendss

# IEE2030.5
https://standards.ieee.org/ieee/2030.5/11216/

https://en.wikipedia.org/wiki/IEEE_2030

https://www.osti.gov/servlets/purl/1993625

*********

Note sfuse

https://www.embedded.com/how-to-properly-authenticate-iot-device-identity/

https://zitadel.com/blog/how-does-iot-authentication-work

quindi utente X ha associato i device Y1 Y2 Y3

questi comunicani con i vari nodi che gli viene detto di comunicare

nel nostro caso avremo alcune operazioni come 

energia emessa (produttori)  -> facile
energia richiesta istantanea (prese per bollitori od altra roba che vorrebbe energia subito e non può aspettare)  -> facile legge l'assorbimento
(sia a livello abitazione (può far comodo), che per alcuni device più potenti)
energia immagazinata - disponibile ad immagazinare  (questa è la parte difficile che devi interoperare che macchine elettriche o altri sistemi di storage)

implementation in 

https://github.com/RoyBellingan/dataSpace/wiki