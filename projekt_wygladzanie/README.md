# Wygładzanie obrazów w Pythonie

Notebook pokazuje, jak filtry dolnoprzepustowe działają na obrazy w dziedzinie częstotliwości. Zawiera porównanie filtra idealnego, Gaussa i Butterwortha oraz przykłady wygładzania zdjęcia satelitarnego i skanu tekstu.

## Uruchomienie

Uruchom poniższe polecenia w terminalu otwartym w folderze `projekt_wygladzanie`.

```powershell
python -m pip install -r requirements.txt
python -m jupyterlab
```

Otwórz `wygladzanie_obrazow.ipynb` i wybierz **Run → Run All Cells**. Możesz też od razu obejrzeć zapisane wyniki. Zachowaj katalog `obrazy` obok notebooka.

## Obrazy wejściowe

| Plik | Źródło w `ImageSmoothingPrezentacja.pdf` |
| --- | --- |
| `obrazy/wzorzec.png` | Rys. 4.40(a), str. 3 |
| `obrazy/tekst.png` | Rys. 4.48(a), str. 11 |
| `obrazy/floryda.png` | Rys. 4.50(a), str. 12, zdjęcie NOAA |

Obrazy to kadry z ilustracji w PDF-ie. Notebook wylicza wyniki filtrowania od nowa i podaje częstotliwości w cyklach na piksel.
