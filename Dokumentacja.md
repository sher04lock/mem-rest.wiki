# REST API
Dokładna dokumentacja endpointów HTTP znajduje się pod adresem: [http://mem-rest.herokuapp.com/docs/](http://mem-rest.herokuapp.com/docs/). Odzwierciedla ona najbardziej aktualny stan API.

# Wysyłanie wiadomości o zdarzeniach

Każda akcja wykonana za pomocą endpointów HTTP, która modyfikuje w jakikolwiek sposób stan bazy danych (dodanie, edycja, usunięcie rekordu) jest rejestrowana i publikowana na kolejce wiadomości. 

Serwisy które chcą korzystać z tych informacji (np. serwis do powiadomień) muszą połączyć się do kolejki wiadomości za pomocą odpowiedniego `routing key` (nazywany też `topic`).

Serwis REST korzysta z poniższych `routingKeys`:
* `orders.add` - na ten `topic` wysyłane są wiadomości dotyczące nowo dodanych obiektów do bazy danych,
* `orders.update` - na ten `topic` wysyłane są wiadomości dotyczące edycji istniejących obiektów,
* `orders.delete` - na ten `topic` wysyłane są wiadomości dotyczące usunięcia obiektu.

Nasłuchujące serwisy mogą korzystać tylko z jednego `topicu` (np. jeśli istotna jest tylko informacja o usuniętych danych) lub mogą wykorzystać specjalny zapis pozwalający na otrzymywanie wszystkich powiadomień: `orders.#` lub `orders.*`.

# Import danych z zewnętrznego serwisu

Serwis REST nasłuchuje na innej kolejce w celu otrzymania obiektów, które mają zostać dodane do bazy danych.
Każda wiadomość jest walidowana i jeśli dane są w odpowiednim formacie, zostają dodane do bazy danych.

Powiadomienia o dodaniu dokumentów za pomocą importu nie są wysyłane, ponieważ tych danych może być bardzo dużo, co wiązałoby się z wygenerowaniem sporej ilości wiadomości i powiadomień, które niekoniecznie są istotne z punktu widzenia biznesowego.

