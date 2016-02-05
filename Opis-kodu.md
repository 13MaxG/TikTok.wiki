* TikTok/ - folder z konfiguracją django
* TikTok/urls.py - plik z konfiguracją adresów
* TikTok/settings.py - właściwa konfiguracja

* news/ - moduł aktualności
* news/models.py - zawiera model pojedynczej wiadomości
* news/views.py
* 	-index: strona główna z wiadomościami
* 	-create: tworzenie nowej wiadomości
* news/urls.py - konfiguracja adresów w module wiadomości
* news/forms.py - plik z formularzami dla news/create
* news/templates/ - folder z szablonami dla modułu wiadomości

* user/ - moduł z zarządaniem użytkownikami
* user/models.py - model rozszerzający standardowego użytkownika django
* user/view.py
* 	-index:  strona z opcjami panelu użytkownika
* 	-login: strona z logowaniem
* 	-logout: strona z wylogowywaniem
* 	-register: strona z rejestracją użytkowników
* 	-detail: wyświetl szczegóły użytkownika
* 	-edit: edytowanie pól użytkownika
* user/urls.py - konfiguracja adresów
* user/forms.py - formularze do logowania i rejestracji
* user/templates/ - katalog z szablonami

* problems/
* problems/models.py - zawiera model Problemu i Komentarza
* problems/view.py
* 	-index: lista problemów
* 	-submit: zgłoszenie problemu
* 	-detail: szczegóły problemu
* 	-comments: komentarze do problemu
* 	-comment: dodwanie komentarza
* 	-download: wyświeltenie treści pdf
* 	-create: dodwanie problemu
* problems/urls.py - konfiguracja adresów
* problems/forms.py - formularze do komentowania, wysyłania złoszenia i dodawanie problemu
* probllem/templates/ - szablony

* submits/
* submits/models.py - zawiera model zgłoszeniami
* submits/views.py
* 	-index:  lista zgłoszeń zalogowanego użytkownika
* 	-detail: szczegóły zgłoszenia
* submits/urls.py - konfiguracja adresów
* submits/templates/ - szablony 

* static/ - folder na rzeczy statyczne, typu obrazki, skrypty JS i kod CSS
* templates/ - folder z bazą szablonową strony


Opis modeli:
Problem:
* 	-name - nazwa problemu
* 	-user - kto dodał problem
* 	-pdf_file_link - link do pliku pdf na serwerze
* 	-pub_date - data publikacji
* 	-users_total - ile osób zgłaszało rozwiązania
* 	-users_did - ilu osobom zaliczono rozwiązanie
	
Comment:
* 	-problem - odnośnik do problemu 
* 	-user - odnośnik do użytkownika 
* 	-content - treść komentarza
* 	-pub_date - data publikajcji

Submit:
* 	-problem - odnośnik do problemu
* 	-user - odnośnik do użytkownika 
* 	-pub_date - data zgłoszenia
* 	-code - zgłoszony kod
* 	-log - wyjście mathematici
* 	-executed  - czy wykonano
* 	-executing - czy jest wykonywany w tym momencie

News:
* 	-content - treść wiadomości
* 	-user - odnośnik do użytkownika
* 	-pub_date - data publikacji

MyUser:
* 	-user - odnośnik 1 do 1
* 	-motto - przykładowe pole