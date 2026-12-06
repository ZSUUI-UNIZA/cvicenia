# Ťahák ZSUUI: príkazy, ktoré na cvičeniach používame

Každý riadok: príkaz, čo robí, krátky príklad. V kóde je desatinná bodka (`0.66`), v texte čiarka (0,66).

## Jupyter a Colab

| príkaz | čo robí | príklad |
|---|---|---|
| `Shift + Enter` | spustí bunku a skočí na ďalšiu | bunky spúšťajte zhora nadol |
| Reštartovať a spustiť všetko | vymaže pamäť a spustí celý notebook znova | Colab: *Prostredie runtime → Reštartovať a spustiť všetko*; Jupyter: *Kernel → Restart & Run All* |
| Uložiť kópiu | uloží vašu prácu (inak sa v Colabe stratí) | Colab: *Súbor → Uložiť kópiu na Disk* |
| chyba v bunke | beh sa zastaví na nej | opravte ju alebo vráťte `None` a spustite znova |

## Python minimum

| príkaz | čo robí | príklad |
|---|---|---|
| `x = 4.0` | priradí hodnotu premennej | `PRAH = 4.0` |
| `==`, `!=`, `<`, `<=` | porovnanie, výsledok `True` alebo `False` | `3 < 4` → `True` |
| `print(f"... {x:.2f}")` | vypíše text s číslom na 2 desatinné | `print(f"správnosť {0.6612:.2f}")` → `správnosť 0.66` |
| `[a, b, c]`, `(a, b)` | zoznam, dvojica | `HLBKY = (1, 3, 12)` |
| `for x in zoznam:` | zopakuje odsadené riadky pre každý prvok | `for p in (3, 5, 7): print(p)` |
| `[f(x) for x in zoznam]` | nový zoznam z výsledkov | `[p * 2 for p in (1, 2)]` → `[2, 4]` |
| `def f(x): ... return y` | funkcia: vstup → výsledok | `def dvakrat(x): return 2 * x` |
| `None` | „zatiaľ nič“, prázdne miesto v úlohe | `HLBKA = None` |

## NumPy (`import numpy as np`)

| príkaz | čo robí | príklad |
|---|---|---|
| `np.array([...])` | pole čísel | `a = np.array([1, 2, 3])` |
| `a > 2` | porovná každý prvok, vráti pole `True`/`False` | `[False, False, True]` |
| `np.mean(a)` | priemer; z `True`/`False` podiel `True` | `np.mean(a > 2)` → `0.333` |
| `np.argmax(a)` | poradie (index) najväčšej hodnoty | `np.argmax([4, 9, 2])` → `1` |
| `a[i]` | prvok na mieste `i` (od 0) | `a[0]` → `1` |
| `np.arange(od, do, krok)` | čísla s krokom (bez hodnoty `do`) | `np.arange(0, 1, 0.25)` → `0, 0.25, 0.5, 0.75` |
| `np.round(a, 2)` | zaokrúhli na 2 desatinné | `np.round(3.14159, 2)` → `3.14` |
| `a.reshape(-1, 1)` | z jedného poľa urobí jeden stĺpec | pole 100 čísel → tabuľka 100 × 1 |

## pandas (`import pandas as pd`)

| príkaz | čo robí | príklad |
|---|---|---|
| `pd.read_csv("subor.csv")` | načíta tabuľku | `df = pd.read_csv("data.csv")` |
| `df.head(3)`, `df.shape` | prvé 3 riadky; (riadky, stĺpce) | `df.shape` → `(2676, 4)` |
| `df.describe()` | priemer, rozptyl, minimum, maximum stĺpcov | prvý pohľad na dáta |
| `df["a"]`, `df[["a", "b"]]` | jeden stĺpec; tabuľka s vybranými stĺpcami | `df["a_std"]` |
| `df[df["a"] > 3]` | riadky, kde podmienka platí | okná s veľkým kolísaním |
| `(podm1) & (podm2)`, `\|`, `~` | a, alebo, nie (zátvorky sú povinné) | `df[(df["a"] > 1) & (df["b"] < 5)]` |
| `df["a"].between(5, 8)` | podmienka od 5 do 8 vrátane | osoby 5 až 8 |
| `df.loc[riadky, "a"]`, `df.iloc[0]` | výber podľa mena; podľa poradia | `df.loc[df["osoba"] <= 4, "a_std"]` |
| `df["nový"] = ...` | pridá stĺpec | `df["beh"] = df["aktivita"] == "beh"` |
| `df.groupby("a")["b"].mean()` | priemer `b` zvlášť pre každú hodnotu `a` | priemer `a_std` pre každú aktivitu |
| `df["a"].value_counts()` | koľkokrát sa hodnota opakuje | počet okien každej aktivity |
| `df.isna().sum()` | počet chýbajúcich hodnôt v každom stĺpci | koľko meraní chýba |
| `df.dropna()`, `df["a"].fillna(x)` | zahodí riadky s chýbajúcou hodnotou; doplní ju | `df["a"].fillna(df["a"].median())` |
| `df["a"].to_numpy()` | stĺpec ako pole NumPy | `dlzka = df["a"].to_numpy()` |

## matplotlib (`import matplotlib.pyplot as plt`)

| príkaz | čo robí | príklad |
|---|---|---|
| `plt.plot(x, y)` | čiara | krivka správnosti podľa hĺbky |
| `plt.scatter(x, y, c=farba)` | body | dve triedy v rovine |
| `plt.hist(a, bins=20)` | histogram | rozdelenie dĺžok lístkov |
| `plt.axvline(x)` | zvislá čiara | čiara prahu |
| `plt.xlabel`, `plt.ylabel`, `plt.title`, `plt.legend()` | popisy osí, nadpis, legenda | `plt.xlabel("prah (cm)")` |
| `plt.show()` | zobrazí graf | posledný riadok bunky s grafom |

## scikit-learn

| príkaz | čo robí | príklad |
|---|---|---|
| `X`, `y` | príznaky (tabuľka: riadok = príklad) a označenia (správne odpovede) | `X = df[["a_std"]]`, `y = df["beh"]` |
| `model = Trieda(parametre)` | vytvorí model | `DecisionTreeClassifier(max_depth=3)` |
| `model.fit(X, y)` | učenie z príznakov a označení | `strom.fit(X_uc, y_uc)` |
| `model.predict(X)` | odpoveď modelu na nové príklady | `strom.predict(X_val)` |
| `model.score(X, y)` | klasifikácia: správnosť; regresia: R² | `strom.score(X_val, y_val)` |
| `model.predict_proba(X)[:, 1]` | pravdepodobnosť triedy 1 | skóre detektora |
| `train_test_split(X, y, test_size=0.2, stratify=y, random_state=0)` | náhodné delenie; `stratify` drží podiel tried, `random_state` rovnaké delenie | odloženie 20 % na test |
| `DummyClassifier(strategy="most_frequent")` | referenčný model: vždy najčastejšia odpoveď | hádanie „nebeží“ |
| `make_pipeline(StandardScaler(), model)` | reťaz krokov; `fit` učí každý krok len z dát, ktoré dostal | škálovanie + kNN |
| `StandardScaler()` | štandardizácia: priemer 0, rozptyl 1 (naučí sa len na učení) | príznaky v rôznych jednotkách |
| `accuracy_score(y, y_pred)` | správnosť | podiel trafených |
| `confusion_matrix(y, y_pred)` | matica zámen: riadky skutočnosť, stĺpce predikcia | koľko pádov detektor prehliadol |
| `precision_score`, `recall_score`, `f1_score` | precíznosť, úplnosť, F1 | metriky pri vzácnej triede |
| `mean_squared_error(y, y_pred)` | stredná kvadratická chyba (regresia) | chyba odhadu vzdialenosti |

## Učenie, validácia, test

| množina | na čo slúži | pravidlo |
|---|---|---|
| učenie (trénovacia) | model sa z nej učí (`fit`) | bežne 60 až 80 % dát |
| validácia | vyberáme na nej nastavenia (hĺbku, prah, model) | nikdy nie podľa testu |
| test | raz na konci zmeria výkon na nových dátach | otvára sa raz, v jednej bunke |

Ak sú si príklady jednej osoby (stroja, miestnosti) podobné, delíme podľa osôb, nie náhodne po riadkoch.
Číslo modelu porovnávame vždy s referenčným modelom.
