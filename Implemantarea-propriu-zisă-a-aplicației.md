**Implemantarea propriu zisă a aplicației**

În scopul realizării temei de proiect, se va implementa aplicația serverului MQTT, ce va constă din interfață grafică realizată în Python utilizând librăria Tkinter, ce reprezintă partea de front-end și logică din spate ce reprezintă partea de back-end. În acest sens ne-am gândit că interfață să prezinte 3 tabele, după cum urmează: tabela cu subiecte, tabela clienți și tabela cu opțiuni. Fiecare dintre cele 3 tabele va avea operații și date specifice. 

Tabela ce va subiectele va stoca toate subiectele de pe sever și va avea o funcționalitatea de a afișa pe tabela cu clienți, toți clienții abonați la acel subiect.

Tabela cu clienți, va conține clienții care sunt conectați la servar și va avea funcctionalitatea de a prezența pe tablă cu subiecte, toate subiectele la care este abonat clientul x.

Tabela cu opțiuni, va conține 2 butoane. Primul buton va realiza deconectarea forțată a clientului din server, iar cel de al doilea de a afișa ultimele 10 subiecte transmise de carte clientul x către server.