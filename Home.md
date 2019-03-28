Documentatia implementarii de AFN.

Structura Stari este formata din variabila inceput care are rolul sa tina starea din care pleaca tranzitiile, dintr-un vector inceput_finale care tine minte starile in care s-au dus tranzitiile din starea inceput si un vector char care tine minte litera din tranzitie.

Functia citire_AFN are ca parametrii vectorul de tip Stari care va memora starile, variabila nr_stari va retine numarul stari a AFN-ului , variabila nr_tranzitii va retine numarul de tranzitii, variabila nr_stari_finale va retine numarul de stari finale, vectorul finale va retine starile finale, vectorul litere va retine literele tranzitiilor. Aceasta functie are ca rol retinerea datelor.

Functia afisare_AFN are ca parametrii Stari A, nr_stari, nr_tranzitii, nr_stari_finale, nr_litere,finale, litere. Aceasta functie are ca rol afisarea datelor.

Functia verificare_cuvant_AFN are ca parametrii o variabila contor_cuvant care incepe de la 0 si creste la fiecare recursie avand rolul de  a stii pozitia literei cuvantului, variabila stare_initiala care este starea de unde se inceapa verificarea cuvantului si variabila nr_stari_finale explicata mai sus, vectorul finale si variabila cuvant care retine cuvantul testat. Functia este recursiva si verifica la fiecare pas daca am ajuns la finalul cuvantului si daca am ajuns cauta printre starile finale, daca gaseste ca cuvantul se termina intr-o stare finala returneaza 1 iar daca nu returneaza 0. Daca cuvantul nu a ajuns la final se continua in urmatoarea stare, si se apeleaza recursiv.
