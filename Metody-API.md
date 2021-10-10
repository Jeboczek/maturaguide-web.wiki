# API.
Dzięki implementacji REST API z usług można korzystać na specjalnie przygotowanej stronie internetowej jak i na aplikacji stworzonej dla systemu Android.

API zawsze zwraca dane w postaci składni JSON.

## Kody błędów
API zwraca następujące kody błędów:
* [200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200) - dla poprawnie wykonanego polecenia.
* [404 Not Found](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404) - dla nieznalezionych danych (np. nie istnieje taki model question który ma określon question_id).
* [400 Bad Request](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400) - dla niespełnienia wymogów składniowych (np. nie ma wymaganego parametru).

## Metody API dostępne w usłudze.
### get_subjects
_GET get_subjects() -> List[Subject]_
> Metoda get_subjects pozwala programiście uzyskać listę wszystkich przedmiotów maturalnych dostępnych w usłudze. Metoda nie potrzebuje ta żadnego parametru.

**Przykład wywołania**

`curl -X GET "http://localhost/api/get_subjects"`

**Przykładowa odpowiedź**

`
[
    {
        "id": 1,
        "name": "Angielski Podstawowy",
        "total_questions": 2
    },
    {
        "id": 2,
        "name": "Matematyka Podstawowa",
        "total_questions": 0
    }
]
`

### get_categories
_GET get_categories(subject_id : int) -> List[Categories]_
> Metoda get_categories pozwala programiście uzyskać listę kategorii, które są połączone z danym przedmiotem. Metoda potrzebuje jednego parametru, który będzie wskazywał na dany przedmiot a jest nim subject_id.

**Przykład wywołania**

`curl -X GET "http://localhost/api/get_categories?subject_id=1"`

**Przykładowa odpowiedź**

`
[
  { "id": 1, "name": "Słuchanie", "total_questions": 2 },
  { "id": 2, "name": "Dobieranie", "total_questions": 0 },
  { "id": 3, "name": "Dopasowywanie nagłówków", "total_questions": 0}
]
`
