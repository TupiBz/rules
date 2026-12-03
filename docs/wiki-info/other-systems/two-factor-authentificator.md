---
icon: material/lock-check-outline
---

# Two Factor Authentificatior
Pe scurt, 2FA-ul este o aplicatie suplimentara pe telefon care va genera un cod din 6 cifre care se schimba periodic. Acel cod va fi folosit la conectarea pe cont cand se schimba ziua calendaristica sau cand vi se schimba IP-ul.

!!! warning "Important de stiut"
    Daca nu aveti 2FA-ul activat iar cineva va intra pe cont, acea persoana poate activa 2FA-ul si sa va blocheze in afara contului.<br>
    Ce mai trebuie sa stiti este ca daca va este sparta adresa de email, cel care a spart-o se poate folosi de aceasta pentru a dobandi acces la 2FA-ul de pe serverul de sa-mp, asadar aveti grija de email si setati un email valid pe cont.


## Cum se activeaza ? 
<p>1. Activarea 2FA-ului se face de pe website-ul RPG, intrand la <b>My Account</b> si apoi la <b>Security</b>. Faceti click pe butonul de activare.</p>
![Activare 2FA](/images/wiki/website/2FA/2FA-activate.png){ width="700" }

<p>2. Se va deschide un fereastra cu un cod QR si o cheie secreta. Cititi cu atentie instructiunile si descarcati aplicatia de 2FA dorita. Nu inchideti fereastra!</p>
<p>Puteti folosi ca aplicatie <b>Google Authenticator</b>, <b>Authy</b> sau alta aplicatie pe care o preferati.</p>
!!! note "De retinut"
    Salvati undeva acel cod lung (cheia secreta) pentru situatiile in care veti pierde accesul la emailul de pe cont.
![Fereastra de activare 2FA](/images/wiki/website/2FA/2FA-window.png){ width="500" }

<p>4. Dupa instalarea aplicatiei dorite, cautati butonul de adaugare si selectati optiunea dorita: scanarea codului QR sau introducerea manuala a cheii secrete (acel cod lung).</p>
![Adaugarea unui cod nou](/images/wiki/website/2FA/2FA-new-entry.png){ width="200" }

<p>5. Daca ati optat pentru metoda de scanare QR, atunci tot ce trebuie sa faceti este sa indreptati camera telefonului inspre codul QR de pe website-ul RPG. Telefonul va recunoaste automat QR-ul si o sa va adauge o intrare noua in aplicatie.</p>
![Scalarea codului QR](/images/wiki/website/2FA/2FA-qr-scan.png){ width="200" }

<p>6. Daca ati optat pentru introducerea manuala, introduceti numele dorit pentru intrare, copiati cheia secreta (acel cod lung) in aplicatie respectand intocmai literele mari, mici si cifrele.</p>
<p>De asemenea lasati bifata optiunea de <b>Time Based</b> deoarece codurile functioneaza doar in functie de asta.</p>
![Introducerea manuala](/images/wiki/website/2FA/2FA-manual-entry.png){ width="200" }

<p>8. Ultimul pas reprezinta adaugarea introducerea codului generat de noua intrare din aplicatie in fereastra de pe website-ul RPG. Introduceti codul acolo, fara spatii, si faceti click pe butonul <b>Activate</b> pentru a va activa 2FA-ul.</p>
![Activare 2FA](/images/wiki/website/2FA/2FA-final-activation.png){ width="500" }


## Cum se dezactiveaza ?
<p>1. Dezactivarea 2FA-ului se face tot de la <b>My Account</b>, intrand la <b>Security</b> si facand click pe butonul de dezactivare.</p>
!!! note "De retinut"
    Nu veti putea dezactiva 2FA-ul fara acces la codul generat de aplicatia cu care a fost activat initial 2FA-ul.
![Dezactivare 2FA](/images/wiki/website/2FA/2FA-deactivate.png){ width="700" }
<p>2. In fereastra care se va deschide va trebui sa introduceti codul generat de aplicatie si sa faceti click pe butonul verde. Veti primi apoi un mesaj de succes si veti vedea 2FA-ul dezactivat.</p>
![Dezactivare finala 2FA](/images/wiki/website/2FA/2FA-final-deactivation.png){ width="700" }
<p>3. In acest moment 2FA-ul de pe cont este complet dezactivat, asadar si riscul de a fi spar este mai mare. Retineti ca este responsabilitatea voastra sa aveti grija de securizarea corecta a contului.</p>


## Alte informatii
* Pentru o protectie sporita, 2FA-ul este obligatoriu pentru persoanele care detin functii pe server (lider, helper, admin) si nu vor putea folosi conturile fara a-l avea activat.
* Daca dezactivati 2FA-ul dupa ce l-ati activat, intrarea veche din aplicatie nu va mai functiona. Este obligatoriu sa folositi intrarea din aplicatie creata la momentul reactivarii 2FA-ului.
* In cazul pierderii sau resetarii telefonului, ori a stergerii aplicatiei, cheia secreta cu care puteti redobandi acces la 2FA poate fi recuperata folosind [sistemul de recuperare](https://www.rpg.b-zone.ro/account/recoverTOTP) 2FA de pe website-ul nostru.
* Codul unic 2FA se introduce o singura data pe zi, acesta fiind valabil pana la ora 00:00 a fiecarei zile, sau pana in momentul cand IP-ul de pe care se face conectarea se schimba, fie de pe website, fie de pe joc.
* Daca nu va schimbati IP-ul sau va conectati din locatii diferite, nu o sa fiti nevoiti sa introduceti codul decat o singura data pe zi.
* Odata introdus, codul generat de aplicatie nu mai poate fi folosit a doua oara, fiecare cod generat de aplicatie are o singura folosire pentru o securitate in plus.
