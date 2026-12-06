# Cvičenia ZSUUI – Základy strojového učenia a umelej inteligencie

Cvičenia k predmetu ZSUUI na Fakulte elektrotechniky a informačných technológií Žilinskej univerzity v Žiline (FEIT UNIZA).
Každý týždeň má jeden Jupyter notebook, ktorý precvičuje prednášku daného týždňa: najprv princíp metódy na jednoduchých
dátach, potom praktický problém z elektrotechniky a informatiky.

## Ako začať

1. V tabuľke nižšie kliknite na **Otvoriť v Colabe** pri svojom týždni (stačí účet Google, nič neinštalujete).
2. V Colabe dajte **Súbor → Uložiť kópiu na Disk**, aby ste si svoju prácu uložili.
3. Bunky spúšťajte zhora nadol (`Shift + Enter`). Dáta si notebook pripraví sám.
4. Na konci notebooku uvidíte, koľko percent úloh sa vám podarilo. Je to **sebakontrola**: do známky sa nepočíta
   a nikam sa neposiela.

Lokálne (Python 3.11 alebo novší):
```
git clone https://github.com/ZSUUI-UNIZA/cvicenia.git
cd cvicenia
pip install -r requirements.txt
jupyter lab
```

Príkazy, ktoré na cvičeniach používame (Jupyter, NumPy, pandas, scikit-learn), sú na jednom mieste v [ťaháku](TAHAK.md).

## Týždne

| Týždeň | Cvičenie | Od princípu k praxi | Notebook |
|---|---|---|---|
| 1 | Od pravidla k učeniu | kosatce Iris → mobil: beží človek? | [Otvoriť v Colabe](https://colab.research.google.com/github/ZSUUI-UNIZA/cvicenia/blob/main/cv01_od_pravidla_k_uceniu/cv01_od_pravidla_k_uceniu.ipynb) |
| 2 | Dáta a ich príprava | tučniaky → inteligentná budova | [Otvoriť v Colabe](https://colab.research.google.com/github/ZSUUI-UNIZA/cvicenia/blob/main/cv02_data_a_priprava/cv02_data_a_priprava.ipynb) |
| 3 | kNN a metriky | číslice a 2D body → detektor pádu | [Otvoriť v Colabe](https://colab.research.google.com/github/ZSUUI-UNIZA/cvicenia/blob/main/cv03_knn_a_metriky/cv03_knn_a_metriky.ipynb) |
| 4 | Lineárna a logistická regresia | body a kosatce → signál Wi-Fi a vzdialenosť | [Otvoriť v Colabe](https://colab.research.google.com/github/ZSUUI-UNIZA/cvicenia/blob/main/cv04_regresia/cv04_regresia.ipynb) |
| 5 | Pravdepodobnosť a Bayes | test na chorobu, spam → samohlásky | [Otvoriť v Colabe](https://colab.research.google.com/github/ZSUUI-UNIZA/cvicenia/blob/main/cv05_bayes/cv05_bayes.ipynb) |
| 6 | Stromy a náhodné lesy | 2D „mesiace“ → diagnostika stroja | [Otvoriť v Colabe](https://colab.research.google.com/github/ZSUUI-UNIZA/cvicenia/blob/main/cv06_stromy_a_lesy/cv06_stromy_a_lesy.ipynb) |
| 7 | SVM | 2D body → čítačka PSČ | [Otvoriť v Colabe](https://colab.research.google.com/github/ZSUUI-UNIZA/cvicenia/blob/main/cv07_svm/cv07_svm.ipynb) |
| 8 | Zhlukovanie a GMM | 2D zhluky → samohlásky bez označení | [Otvoriť v Colabe](https://colab.research.google.com/github/ZSUUI-UNIZA/cvicenia/blob/main/cv08_zhlukovanie/cv08_zhlukovanie.ipynb) |
| 9 | Úvod do neurónových sietí | XOR → prijímač 16-QAM | [Otvoriť v Colabe](https://colab.research.google.com/github/ZSUUI-UNIZA/cvicenia/blob/main/cv09_neuronove_siete/cv09_neuronove_siete.ipynb) |
| 10 | Hlboké učenie | číslice → signál mobilu | [Otvoriť v Colabe](https://colab.research.google.com/github/ZSUUI-UNIZA/cvicenia/blob/main/cv10_hlboke_ucenie/cv10_hlboke_ucenie.ipynb) |
| 11 | Siete v praxi | konvolúcia a pozornosť → autoenkodér | [Otvoriť v Colabe](https://colab.research.google.com/github/ZSUUI-UNIZA/cvicenia/blob/main/cv11_siete_v_praxi/cv11_siete_v_praxi.ipynb) |
| 12 | Pokročilé a moderné modely | jazykový model z rozprávok → EKG v hodinkách | [Otvoriť v Colabe](https://colab.research.google.com/github/ZSUUI-UNIZA/cvicenia/blob/main/cv12_moderne_modely/cv12_moderne_modely.ipynb) |

## Pravidlá
- Úlohy riešte sami. Riešenia nie sú súčasťou repozitára; kontrola v notebooku vám povie, či ste na dobrej ceste,
  ale správnu odpoveď neprezradí.
- Dáta v cvičeniach sú simulované, ak nie je uvedené inak (číslice a obrázky zo scikit-learn, tučniaky Palmer – CC0).
- Chyby a otázky hláste vyučujúcemu na cvičení alebo cez *Issues* v tomto repozitári.

© 2026 Maroš Jakubec, FEIT UNIZA.
