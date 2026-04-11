# Reguły Digi

Zakładka Reguły Digi służy do określenia, w jaki sposób APRSBox ma obsługiwać i powtarzać ramki odbierane z danego interfejsu. Powtarzanie ramek innych stacji jest jednym z podstawowych mechanizmów budowania sieci APRS, ponieważ pozwala zwiększać zasięg i skutecznie przekazywać ruch radiowy dalej.

W APRSBox proces ten realizowany jest w formie uporządkowanego łańcucha przetwarzania. Każda ramka przechodzi kolejno przez zdefiniowane bloki, umieszczone pomiędzy wskazanym odbiornikiem a nadajnikiem. Na każdym etapie można sprawdzić określone warunki, zmodyfikować sposób dalszego przekazania ramki albo ją odrzucić. Dzięki temu reguły Digi pozwalają w elastyczny i przejrzysty sposób kontrolować, które pakiety mają być powtarzane oraz na jakich zasadach.

W systemie można zdefiniować dowolną liczbę niezależnych łańcuchów przetwarzania, łączących wybrany odbiornik z wybranym nadajnikiem. Pozwala to budować osobne ścieżki dla różnych interfejsów, pasm albo scenariuszy działania. Każdy taki łańcuch jest jednak unikalny, co oznacza, że ta sama para źródło i cel nie może zostać utworzona drugi raz. Innymi słowy, jeśli istnieje już połączenie danego RX z danym TX, system nie pozwoli dodać identycznego łańcucha ponownie.

<img width="1059" height="352" alt="Zrzut ekranu 2026-04-11 o 07 45 45" src="https://github.com/user-attachments/assets/7524241b-f5e3-4420-b047-3a4753da5470" />

Po dodaniu nowego łańcucha należy najpierw uzupełnić jego podstawową konfigurację. W tym kroku nadajemy mu własną nazwę, a następnie wskazujemy źródło, czyli interfejs odbiorczy RX, oraz cel, czyli interfejs nadawczy TX. To właśnie te dwa punkty wyznaczają początek i koniec całego procesu przetwarzania ramek. W celu przetestowania działania reguł, przed przekazaniem ruchu do nadajnika, możemy skorzystać z celu "Black Hole". Jest to specjalny interfejs gdzie przetworzone ramki nie są wysyłane nigdzie.

<img width="1057" height="277" alt="Zrzut ekranu 2026-04-11 o 07 51 07" src="https://github.com/user-attachments/assets/32b47e46-d0f7-46fd-82db-da30b42d1ddf" />


W kolejnym kroku budujemy logikę działania łańcucha, wybierając odpowiednie bloki filtrów i reguł z panelu dostępnego po lewej stronie. Dodane elementy tworzą sekwencję przetwarzania, przez którą będzie przechodziła każda odebrana ramka. W zależności od użytych bloków można zdecydować, które pakiety mają być przepuszczane dalej, które mają zostać zmodyfikowane, a które powinny zostać odrzucone.


1. [Reguła ścieżki](regula-sciezki)
2. [Reguła Filtr ścisły](regula-filtr-scisly)
3. [Filtr duplikatów (viscous-delay)](filtr-duplikatow)
4. [Filtr tylko direct](filtr-tylko-direct)
5. [Filtr digi](filtr-digi)
6. [Filtr znaków](filtr-znakow)
7. [Filtr typu pakietu](filtr-typu-pakietu)
8. [Filtr ikon](filtr-ikon)
9. [Filtr odległości](filtr-odleglosci) (planowany)
10. [Filtr limitu tempa](filtr-limitu-tempa)
11. [Filtr limit na znak](filtr-limit-na-znak)





