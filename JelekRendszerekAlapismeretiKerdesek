
### Jelek és rendszerek - Alapismereti kérdések

#### 1. Mikor páros és mikor páratlan egy jel?

Egy valós jel szimmetriája a független változó (például az idő, $t$) előjelének változtatásával vizsgálható.

*   **Páros a jel, ha** $x(t) = x(-t)$.
*   **Páratlan a jel, ha** $x(t) = -x(-t)$.

**Minden valós jel felbontható** páros ($x_p(t)$) és páratlan ($x_n(t)$) összetevőinek összegére, ahol $x(t) = x_p(t) + x_n(t)$.

#### 2. Mikor folytonos és mikor diszkrét értékű egy jel?

Ez a felosztás a jel **értékkészlete** ($\mathbb{X}$) alapján történik.

*   **Folytonos értékű a jel, ha** az értékkészlete folytonos, például $\mathbb{X} \subseteq \mathbb{R}$. Az ilyen jel tetszőlegesen kis változásokat is közvetíthet.
*   **Diszkrét értékű a jel** (más néven szakaszos, kvantált, lépcsős), **ha** csak véges számú, meghatározott értéket vehet fel, azaz az értékkészlete diszkrét.

#### 3. Mikor folytonos idejű (FI) és mikor diszkrét idejű (DI) egy jel?

Ez a felosztás a jel **értelmezési tartománya** ($\mathbb{T}$) alapján történik, ami a független változóra (leggyakrabban az időre, $t$) vonatkozik.

*   **Folytonos idejű (FI) jel, ha** a független változó (egy adott tartományban) megszakítás nélkül fennáll. A jelek végtelen sok értékre meghatározottak. Ekkor általában $\mathbb{T} \subseteq \mathbb{R}$. Jelölése: $x(t)$.
*   **Diszkrét idejű (DI) jel, ha** a jel csak a független változó adott értékeinél meghatározott (szaggatott), más értékekre nem definiált. Időbeli jel esetén a mintavételezés általában egyenletes, $t = nT$, ahol $T$ a mintavételezés periódusa és $n$ egész szám. Jelölése: $x[n]$ vagy $x[k]$.

#### 4. Mikor determinisztikus és mikor sztochasztikus egy jel?

Ez a felosztás az **érték meghatározottsága** szerint történik.

*   **Determinisztikus a jel, ha** az értéke a független változó minden értékére ismert vagy meghatározható. Egyértelműen megadható egy meghatározott függvénnyel, azaz zárt matematikai összefüggéssel modellezhető.
*   **Sztochasztikus a jel, ha** véletlen lefolyású. Ebben az esetben nem tudunk egyértelmű időfüggvényt megadni, mivel a nagyszámú hatás nem megismerhető, vagy a folyamat természeti jellegéből adódóan ismeretlen. Csak a valószínűség-számítási módszereivel írható le (pl. amplitúdóeloszlás, várható érték).

#### 5. Definiálja a periodikus jelek fogalmát!

**Periodikus jelnek** azokat a jeleket nevezzük, amelyek szabályosan ismétlődnek.

*   **Definíció (FI esetben):** $x(t) = x(t + T)$, ahol **$T$ a periódusidő**.

#### 6. Mit nevezünk harmonikus jelnek?

A **harmonikus jel** a periodikus jelek egyik alcsoportja.

*   Jellemzője, hogy egyetlen frekvenciakomponensből áll.
*   Matematikailag egy állandó szögsebességgel forgó vektor vetületének írható le.
*   Képlete: $x(t) = A \cdot \cos(2\pi f t + \phi) = A \cdot \cos(\omega t + \phi)$.

#### 7. Milyen paraméterek hordoznak információt egy harmonikus jel esetén?

Egy harmonikus jel esetén a következő paraméterek hordoznak információt:

1.  **Amplitúdó** ($A$).
2.  **Szögfrekvencia** ($\omega$, vagy $f$ frekvencia).
3.  **Fázis** ($\phi$).

#### 8. Mikor stacionárius egy jel?

A stacionárius fogalma a sztochasztikus jelekre vonatkozik.

*   **Stacionárius eset:** Akkor áll fenn, ha a jel sűrűségfüggvénye a jel teljes értelmezési tartományán **állandó**. Ha a jel normális eloszlású, akkor a várható érték és a szórás is állandó.
*   *Ezzel szemben* a nem stacionárius esetben a valószínűségi jellemzők függnek a független változótól.

#### 9. Miket nevezünk analóg, illetve digitális jeleknek?

Ez a felosztás az **információ megjelenési formája** szerint történik.

*   **Analóg jel:** Az információt a jelhordozó fizikai mennyiség értéke vagy értékváltozása **közvetlenül** képviseli. Képes tetszőlegesen kis változásokat is közvetíteni.
*   **Digitális jel:** Az információ a jelhordozó számjegyet kifejező, **diszkrét, jelképi értékeiben** (kódjaiban) van jelen. Egy digitális jel szükségszerűen **diszkrét idejű** és **diszkrét értékű**.

#### 10. Definiálja a belépő jel fogalmát!

**Belépő jel** (vagy kaulizális jel) olyan jelet jelent, amely a $t < 0$ (vagy $n < 0$) értékekre nulla értékű.

*   A belépő jel a $t=0$ időponttól fellépő hatások leírására szolgál.
*   Egy tetszőleges $x(t)$ jelből belépő jel készíthető a Heaviside függvénnyel való szorzással: $x_{belépő}(t) = x(t) \cdot h(t)$.

#### 11. Mit nevezünk egy jel ablakozásának?

**Ablakozásnak** nevezzük azt a műveletet, amikor egy jelből az adott ablakba eső részt "kivágjuk".

*   Az ablak az az időtartomány, ahol a jelet mérjük, vagy egy adott műveletet végzünk rajta.
*   Ablakfüggvény (például egy négyszögjel) segítségével végezhető el. Példa: $x_{ablakozott}(t) = x(t) \cdot (h(t) - h(t-2))$.

#### 12. Definiálja az FI és DI ugrásfüggvényt!

A források az ugrásfüggvényt leggyakrabban **Heaviside függvénynek** nevezik.

*   **Folytonos idejű (FI) ugrásfüggvény (Heaviside, $h(t)$):**
    $$h(t) = \begin{cases} 0 & t < 0 \\ 1 & t \geq 0 \end{cases}$$
    (A források jelölései között szerepel még: $\varepsilon(t)$, $u(t)$, $1(t)$ is, és a $t=0$ pontban több definíció is létezik, de a fenti a leggyakoribb továbbra is használt alak).
*   **Diszkrét idejű (DI) ugrásfüggvény (Heaviside, $h[n]$):**
    $$h[n] = \varepsilon[n] = u[n] = \begin{cases} 0, & \text{ha } n < 0 \\ 1, & \text{ha } n \geq 0 \end{cases}$$
    Ez azt jelenti, hogy a függvény értéke $n < 0$ ütemekre 0, $n \geq 0$ ütemekre pedig 1.

#### 13. Definiálja az FI és DI Heaviside függvényt!

(Lásd 12. pont. A Heaviside függvény a legelterjedtebb ugrásfüggvény).

#### 14. Hogyan adható meg egy négyszögjel Heaviside függvények segítségével? Írjon fel egy példát!

Egy **négyszögjel** (vagy négyszög impulzus, "pulse") két eltolt Heaviside függvény különbségeként adható meg.

*   A négyszögjel előállításához a Heaviside függvényt el kell tolni az impulzus kezdeti és végpontjához.
*   **Példa:** $h(t+1) - h(t-1)$. Ez a jel $-1$-től $+1$-ig tart, utána $t>1$ esetén már 0 értékű.

#### 15. Definiálja az FI és DI sorompó jelet!

*   **Folytonos idejű (FI) sorompó jel (Ramp function, $r(t)$):**
    $$r(t) = \begin{cases} t & t \geq 0 \\ 0 & t < 0 \end{cases}$$.
    Ez a jel $t=0$-tól való lineáris növekményt jelent, és egy elterjedt vizsgálójel. A sorompófüggvény az egységugrás **integráljaként** állítható elő: $r(t) = \int_{-\infty}^{t} h(\tau) d\tau$.
*   **Diszkrét idejű (DI) sorompó jel:** A DI integrálás (kumulatív összeg) a DI Heaviside függvényre alkalmazva adja a DI sorompó jelet.

#### 16. Definiálja az FI és DI Dirac delta impulzust!

*   **Folytonos idejű (FI) Dirac delta impulzus ($\delta(t)$):**
    $$\delta(t) = \begin{cases} \infty & t = 0 \\ 0 & t \neq 0 \end{cases} \quad \text{és} \quad \int_{-\infty}^{\infty} \delta(t) dt = 1$$.
    Ez egy idealizált jel, ami nem függvény, hanem disztribúció. Kiemelt jelentőségű vizsgálójel pillanatnyi hatások leírására.
*   **Diszkrét idejű (DI) Dirac delta impulzus ($\delta[n]$):**
    $$\delta[n] = \begin{cases} 0 & n \neq 0 \\ 1 & n = 0 \end{cases}$$.
    A DI delta mindenhol értelmezett és korlátos. Tulajdonsága, hogy $\sum_{-\infty}^{\infty} \delta[n] = 1$.

#### 17. Mit ad meg egy tetszőleges folytonos jel Dirac delta impulzussal való szorzatának integrálja?

Egy tetszőleges, a $t=0$ helyen folytonos $x(t)$ jel Dirac delta impulzussal való szorzatának integrálja az adott jel **nullában vett értékét** adja meg (szitáló tulajdonság).

$$\int_{-\infty}^{+\infty} x(t) \cdot \delta(t) dt = x(0)$$.

Általánosítva, ha a delta el van tolva $t_0$ idővel, az eredmény $x(t_0)$:
$$\int_{-\infty}^{\infty} x(t) \delta(t - t_0) dt = x(t_0)$$. Ez a mintavételezés elméleti leírásánál is alkalmazható egy $t_0$ időpontban.

#### 18. Adja meg legalább 3 főbb tulajdonságát a Dirac delta impulzus függvénynek!

Főbb tulajdonságai (a folytonos idejű, FI, Dirac delta impulzusra vonatkozóan):

1.  **Definícióból eredő: Pillanatnyi, egységnyi intenzitású hatás:** Értéke végtelen a $t=0$ időpontban, és nulla mindenhol máshol ($t \neq 0$), miközben az integrálja egységnyi: $\int_{-\infty}^{\infty} \delta(t) dt = 1$.
2.  **Szitáló (Sifting) tulajdonság:** Bármely folytonos $x(t)$ jel Dirac-deltával vett szorzatának integrálja a jelnek a delta helyén vett értékét adja: $\int_{-\infty}^{\infty} x(t) \cdot \delta(t - t_0) dt = x(t_0)$.
3.  **Kapcsolata a Heaviside függvénnyel:** A Heaviside függvény idő szerinti deriváltja a Dirac delta impulzus: $\frac{dh(t)}{dt} = \delta(t)$.

*(További tulajdonságok: Nem korlátos amplitúdójú, végtelen értékű; energiája végtelen; szorzattulajdonság: $x(t) \delta(t) = x(0) \delta(t)$; időtükrözésre szimmetrikus: $\delta(-t) = \delta(t)$).*

#### 19. Milyen klasszikus, a rendszerek vizsgálatánál sokszor alkalmazott vizsgálójeleket ismer? Írja le a köztük lévő matematikai kapcsolatot!

A klasszikus, idealizált vizsgálójelek (vagy gerjesztőjelek) a következők:

1.  **Dirac delta impulzus** ($\delta(t)$).
2.  **Heaviside/Egységugrás függvény** ($h(t)$).
3.  **Sorompó/Rámpa függvény** ($r(t)$).

**A köztük lévő matematikai kapcsolat (FI esetben):**

Ezek a jelek az integrálás és deriválás műveletekkel kapcsolódnak egymáshoz:

*   A Dirac delta impulzus integrálja a Heaviside függvény: $h(t) = \int_{-\infty}^{t} \delta(\tau) d\tau$.
*   A Heaviside függvény integrálja a Sorompó függvény: $r(t) = \int_{-\infty}^{t} h(\tau) d\tau$.
*   Megfordítva, a Sorompó függvény deriváltja a Heaviside függvény: $h(t) = \frac{dr(t)}{dt}$.
*   A Heaviside függvény deriváltja a Dirac delta impulzus: $\frac{dh(t)}{dt} = \delta(t)$.

**Összefoglalva:** Sorompó $\xrightarrow{\text{deriválás}}$ Heaviside $\xrightarrow{\text{deriválás}}$ Dirac delta.

#### 20. Definiálja az impulzussorozatot! Milyen szerepe van a mintavételezés elméleti tárgyalásában?

**Impulzus sorozat (Dirac fésű, $comb(t)$ vagy $p(t)$):**

*   **Definíció:** Periodikus függvény, amely minden $T$ periódusában tartalmaz egy ideális Dirac delta impulzust.
*   **Matematikai alakja:**
    $$comb(t) = p(t) = \sum_{n=-\infty}^{\infty} \delta(t - nT)$$.

**Szerepe a mintavételezés elméleti tárgyalásában:**

*   Az impulzussorozat segítségével modellezhető egy folytonos idejű $x(t)$ jel **ideális mintavételezése**.
*   A mintavételezett jel ($\tilde{x}(t)$) megkapható az eredeti jel és a Dirac fésű szorzataként: $\tilde{x}(t) = x(t) \cdot comb(t)$. Ez a modell azt írja le, hogy a jel csak a mintavételek helyén van értelmezve, $t = nT$ időpontokban.

#### 21. Adja meg a $\text{sinc}(t)$ és a normalizált $\text{sinc}(t)$ függvény definícióját!

*   **$\text{sinc}(t)$ függvény (nem normalizált alak):**
    $$\text{sinc}(t) = \frac{\sin(t)}{t}$$.
*   **Normalizált $\text{sinc}(t)$ függvény:**
    $$\text{sinc}(t) = \frac{\sin(\pi t)}{\pi t}$$.

A normalizált alak jellemzője, hogy $t$ egész értékeire a függvény értéke 0. A Shannon-féle mintavételi tétel leírásában a normalizált sinc függvény játszik szerepet az eredeti jel rekonstruálásában.

#### 22. Adja meg egy $x(t)$ jel teljesítményének pillanatnyi értékét!

Egy általános, komplex értékű jel esetén a pillanatnyi teljesítmény $p(t)$ a jel abszolút értékének négyzete:

$$p(t) = |x(t)|^2 = x(t) \cdot x^*(t)$$,

ahol $x^*(t)$ az $x(t)$ jel komplex konjugáltja. (Ha $R=1 \Omega$ ellenállást feltételezünk, akkor ez megegyezik a disszipált teljesítménnyel $p(t) = u^2(t)$ vagy $i^2(t)$).

#### 23. Adja meg egy $x(t)$ jel egy adott időintervallumon vett energiáját FI és DI esetben!

A jel energiája (egységnyi ellenálláson disszipált energia) az adott időintervallumon a pillanatnyi teljesítmény integrálja (FI) vagy összege (DI).

*   **Folytonos idejű (FI) energia ($E_{t_1, t_2}$):**
    $$E_{t_1, t_2} = \int_{t_1}^{t_2} |x(t)|^2 dt$$.
*   **Diszkrét idejű (DI) energia ($E_{n_1, n_2}$):**
    $$E_{n_1, n_2} = \sum_{k=n_1}^{n_2} |x[k]|^2$$.

#### 24. Adja meg egy $x(t)$ jel egy adott időintervallumon vett átlagos (effektív) teljesítményét FI és DI esetben!

Az átlagos vagy effektív teljesítmény a vizsgált intervallumon vett energia időtartamra vetített átlaga.

*   **Folytonos idejű (FI) átlagos teljesítmény ($P_{t_1, t_2}$):**
    $$P_{t_1, t_2} = \frac{1}{t_2 - t_1} \int_{t_1}^{t_2} |x(t)|^2 dt$$.
*   **Diszkrét idejű (DI) átlagos teljesítmény ($P_{n_1, n_2}$):**
    $$P_{n_1, n_2} = \frac{1}{n_2 - n_1 + 1} \sum_{k=n_1}^{n_2} |x[k]|^2$$.

#### 25. Definiálja a folytonos és a diszkrét konvolúció műveletét!

A konvolúció a jelek közötti alapvető művelet, jelölése: $*$.

*   **Folytonos (idejű) konvolúció (FI):** Két $x(t)$ és $s(t)$ jel konvolúciója, ami $y(t)$ választ ad:
    $$y(t) = x(t) * s(t) = \int_{-\infty}^{\infty} x(\tau) s(t - \tau) d\tau$$.
    *Lényegét tekintve a konvolúció négy lépésből áll: 1. reflexió ($s(-\tau)$), 2. eltolás ($s(t-\tau)$), 3. szorzás ($x(\tau) \cdot s(t-\tau)$), 4. integrálás (terület meghatározása).*
*   **Diszkrét (idejű) konvolúció (DI):** Két $x[n]$ és $s[n]$ jel konvolúciója, ami $y[n]$ választ ad:
    $$y[n] = x[n] * s[n] = \sum_{i=-\infty}^{\infty} x[i] \cdot s[n - i]$$.
    *Ez az elv hasonló lépéseket követ, mint az FI esetben, de az integrál helyett összegzést alkalmaz.*

**A konvolúció fontossága:** SISO LTI rendszerek esetén a $y(t)$ válaszjel megadható az $u(t)$ bemenet és a rendszer $g(t)$ súlyfüggvényének konvolúciójaként: $y(t) = u(t) * g(t)$. Ez a kapcsolat teszi a konvolúciót alapvető eszközzé a rendszeranalízisben..

### 26. Sorolja fel a konvolúció műveletének legalább 3 főbb tulajdonságát!

A konvolúció művelete (jelölése: $*$) az alábbi főbb tulajdonságokkal rendelkezik (folytonos idejű, FI, esetben megadva):

1.  **Kommutativitás (felcserélhetőség):** A konvolúció sorrendje felcserélhető.
    $$y(t) = x(t) * s(t) = s(t) * x(t)$$
2.  **Asszociativitás (csoportosíthatóság):** Több jel konvolúciója tetszőlegesen csoportosítható.
    $$x(t) * z(t) * s(t) = x(t) * (z(t) * s(t))$$
3.  **Disztributivitás (széttagolhatóság):** A konvolúció disztributív az összeadásra nézve.
    $$x(t) + z(t) * s(t) = x(t) * s(t) + z(t) * s(t)$$

*(Egy további fontos tulajdonság: Konvolúció a Dirac impulzussal: $x(t) * \delta(t) = x(t)$).*

### 27. Mik egy rendszer lehetséges üzemmódjai?

Egy rendszernek három lehetséges üzemmódja van, amely a viselkedését jellemzi:

1.  **Egyensúlyi üzemmód (stacionárius):** Ekkor az **energiaszintek nem változnak**. A jelekből kevés információ nyerhető.
2.  **Átmeneti üzemmód (tranziens):** A rendszer kiinduló helyzetből egyensúlyi vagy periodikus helyzetbe tart. Ez az üzemmód a jelekben **nagy információtartalmat** hordoz.
3.  **Periodikus üzemmód:** A rendszer egyenlő időközönként ugyanabba az állapotba kerül. Ekkor az energia a rendszer energiatárolói között vándorol.

### 28. Mit nevezünk SISO illetve MIMO rendszereknek?

A rendszerek osztályozhatók a bemenetek ($u(t)$) és kimenetek ($y(t)$) száma alapján:

*   **SISO (Single-Input, Single-Output) rendszer:** **Egy bemenettel** ($u(t)$) és **egy kimenettel** ($y(t)$) rendelkezik.
*   **MIMO (Multiple-Input, Multiple-Output) rendszer:** **Több bemenettel** és **több kimenettel** rendelkezik.

*(A forrás említi még a SIMO (Single-Input, Multiple-Output) és a MISO (Multiple-Input, Single Output) rendszereket is).*

### 29. Definiálja a folytonos, illetve a diszkrét rendszerek fogalmát! Adjon példát!

A rendszerek a gerjesztés és válaszjel időbeli felosztása alapján is osztályozhatók:

*   **Folytonos rendszer (FI):** Ha a rendszer **gerjesztése ($u(t)$) és válaszjele ($y(t)$) folytonos idejű (FI)**.
    *   **Matematikai modellje:** Differenciálegyenlettel írható le.
    *   **Példa:** Egy RC-kör (ellenállás és kondenzátor).
*   **Diszkrét rendszer (DI):** Ha a rendszer **gerjesztése ($u[n]$) és válaszjele ($y[n]$) diszkrét idejű (DI)**.
    *   **Matematikai modellje:** Differenciaegyenlettel írható le.

### 30. Definiálja a kauzális rendszer fogalmát! Adjon példát!

*   **Kauzális rendszer (Ok-okozati rendszer):** Olyan rendszer, amelyben **ok-okozati kapcsolat** van a gerjesztés $u(t)$ és a válasz $y(t)$ között.
*   A rendszer $t_0$-beli válasza **csak a gerjesztés $t \leq t_0$ időhöz tartozó értékeitől függ**. A kauzális rendszernek nincs "előrelátó képessége".
*   **Példa:**
    *   **Valós fizikai rendszerek** mind kauzálisak.
    *   Egy **integrátor** $y(t) = \int_{-\infty}^{t} u(\tau) d\tau$.

### 31. Definiálja a statikus, illetve a dinamikus rendszerek fogalmát! Adjon példát!

A rendszerek osztályozása a memóriájuk vagy energiatároló képességük szerint:

*   **Statikus rendszer (Memóriamentes):**
    *   Kimenete csak az **adott pillanatban jelentkező gerjesztéstől** függ.
    *   Nincs állapota, az állapotvektor ($x(t)$) nulla.
    *   **Matematikai modellje:** Algebrai egyenlet.
    *   **Példa:** Ellenállás, amit az $U(t) = R \cdot I(t)$ Ohmi törvény ír le.
*   **Dinamikus rendszer (Memóriával rendelkező):**
    *   Kimenete **függ a múltbeli gerjesztéstől is**.
    *   Memóriával rendelkezik, fizikai interpretációja szerint **energiatárolókat** tartalmaz.
    *   **Matematikai modellje:** $n$-ed rendű differenciálegyenlet.
    *   **Példa:** Kondenzátor, $U(t) = \frac{1}{C} \int_{0}^{t} I(\tau) d\tau$.

### 32. Definiálja a koncentrált, illetve az elosztott paraméterű rendszerek fogalmát!

A rendszerek térbeli leírásuk alapján is feloszthatók:

*   **Koncentrált paraméterű rendszerek:** Olyan rendszerek, amelyek belső összefüggései **nem függnek térbeli koordinátáktól**.
    *   A paraméterek idealizáltak.
    *   **Modellje:** Közönséges (idő szerinti) differenciálegyenlet.
*   **Elosztott paraméterű rendszerek:** Olyan rendszerek, amelyek belső összefüggései **függnek a térbeli koordinátáktól**.
    *   **Modellje:** Parciális differenciálegyenlettel írható le (idő és térbeli koordináták).

### 33. Definiálja a homogén rendszer fogalmát! Adjon példát!

*   **Homogén rendszer:** Akkor homogén, ha a bemenő jel felerősítésére/skálázására a kimenet ugyanolyan arányban erősödik/skálozódik.
    *   Ha $u(t) \to_{\Sigma} y(t)$, akkor $A \cdot u(t) \to_{\Sigma} A \cdot y(t)$.
    *   **Következménye:** Nulla bemenetre a válasz is nulla értékű. A rendszer leíró egyenlete **nem tartalmaz szabad tagot**.
*   **Példa (Homogén):** $y(t) = 2 \cdot u(t)$.
*   **Példa (Nem homogén):** $y(t) = 2 \cdot u(t) + 1$ (ahol az "1" a szabad tag).

### 34. Definiálja az additív rendszer fogalmát!

*   **Additív rendszer:** Olyan rendszer, amelynél a hatások felbonthatók, azaz két bemenet összegére adott válasz megegyezik a két bemenetre külön-külön adott válasz összegével.
    *   Ha $u_1(t) \to_{\Sigma} y_1(t)$ és $u_2(t) \to_{\Sigma} y_2(t)$, akkor $u_1(t) + u_2(t) \to_{\Sigma} y_1(t) + y_2(t)$.

### 35. Definiálja a lineáris rendszer fogalmát! Adjon példát lineáris és nemlineáris rendszereket leíró matematikai modellekre!

*   **Lineáris rendszer:** Az a rendszer, amely egyszerre **homogén és additív**. Érvényes rá a **szuperpozíció elve**.
    *   **Definíció:** Ha $u_1(t) \to_{\Sigma} y_1(t)$ és $u_2(t) \to_{\Sigma} y_2(t)$, akkor $A u_1(t) + B u_2(t) \to_{\Sigma} A y_1(t) + B y_2(t)$.

*   **Példák matematikai modellekre:**
    *   **Lineáris modell (Differenciálegyenlet):** A $y(t)$, $u(t)$ jelek és deriváltjai **csak első hatványon** és transzcendens függvények nélkül szerepelnek.
        $$a_2 \frac{d^2y(t)}{dt^2} + a_1 \frac{dy(t)}{dt} + a_0 y(t) = b u(t)$$
        Másik példa: $y(t) = \sin(t) \cdot u(t)$.
    *   **Nemlineáris modell:** A változók (pl. $y(t)$ vagy $u(t)$) nem csak első hatványon szerepelnek, vagy transzcendens függvényekbe vannak beágyazva.
        $$a_2 \frac{d^2y(t)}{dt^2} + a_1 \frac{dy(t)}{dt} + a_0 y^2(t) + 1 = b u(t)$$
        Másik példa: $y(t) = \sin(u(t))$.

### 36. Definiálja az időinvariáns rendszer fogalmát!

*   **Időinvariáns rendszer:** Olyan rendszer, amelynek **válasza nem függ a gerjesztés időpontjától**.
    *   Ha $u(t) \to_{\Sigma} y(t)$, akkor a gerjesztés eltolása az időben ($u(t - t_0)$) a válasz az időben eltolt alakját adja: $u(t - t_0) \to_{\Sigma} y(t - t_0)$.
    *   Az **azonos gerjesztésre azonos válasz** érkezik, függetlenül attól, hogy mikor történt a gerjesztés.
    *   A rendszer paraméterei nem függnek az időtől; a matematikai modellben $t$ (idő) önállóan nem szerepel.

### 37. Definiálja a determinisztikus, illetve a sztochasztikus rendszerek fogalmát!

A rendszerek belső összefüggéseinek természete szerint:

*   **Determinisztikus rendszer:** Olyan rendszer, amelynek **belső összefüggései determinisztikus módon leírhatók**.
    *   A bemeneti $u(t)$ és kimeneti $y(t)$ jelek determinisztikus jelek.
    *   Az állapotváltozók értéke egzaktul meghatározható.
*   **Sztochasztikus rendszer:** Olyan rendszer, amelynek **belső összefüggései egy része véletlenszerű**.
    *   A sztochasztikus modell valószínűségi változót tartalmaz.
    *   A kimenő jel $y(t)$ sztochasztikus jel.

### 38. Definiálja az LTI rendszer fogalmát és magyarázza meg kiemelt szerepét!

*   **LTI (Lineáris, Időinvariáns) rendszer:** Az LTI rendszer olyan rendszer, amely **lineáris** (érvényes a szuperpozíció elve) **és időinvariáns** (a válasz nem függ a gerjesztés időpontjától).
*   **Kiemelt szerepe:**
    1.  **Szuperpozíció elve:** Az LTI rendszerekre érvényes a szuperpozíció elve, ami lehetővé teszi, hogy az összetettebb hatásokat részekre bontva, egyszerűbben vizsgáljuk.
    2.  **Modellezés alapja:** A jel- és rendszerelmélet számos eleme, definíciója és művelete kifejezetten LTI rendszerekre érvényes.
    3.  **Konvolúciós tétel:** A legfontosabb szerepe az, hogy **tetszőleges $u(t)$ bemenet esetén a rendszer $y(t)$ válasza megadható a bemenet és a rendszer $g(t)$ súlyfüggvényének konvolúciójaként**: $y(t) = u(t) * g(t)$. Ez teszi az LTI rendszereket teljesen jellemezhetővé a súlyfüggvényükön keresztül.

### 39. Definiálja a súlyfüggvényt!

*   **Súlyfüggvény ($g(t)$ vagy $h(t)$):** A súlyfüggvény egy LTI rendszerre vonatkozó jellegzetes válasz.
*   Definíció szerint a súlyfüggvény az a jel, amelyet a rendszer akkor szolgáltat, ha a **bemenete egy Dirac delta impulzus** ($\delta(t)$).
    $$\delta(t) \to_{\Sigma} g(t)$$
*   **Jelentősége:** A súlyfüggvény (impulzusválasz) **teljes mértékben jellemzi az LTI rendszert**. Ezen keresztül adható meg a rendszer tetszőleges gerjesztésre adott válasza (konvolúció útján).

### 40. Írja le két SISO LTI rendszer soros és párhuzamos kapcsolását azok súlyfüggvényeinek felhasználásával!

Legyen $g_1(t)$ és $g_2(t)$ a két SISO LTI rendszer súlyfüggvénye. Az eredő rendszer súlyfüggvényét $g_e(t)$ jelöli.

1.  **Soros kapcsolás (kaszkád):**
    *   Az eredő rendszer súlyfüggvénye az egyes súlyfüggvények **konvolúciója**.
    *   $g_e(t) = g_1(t) * g_2(t)$.
    *   *Megjegyzés: Ez a kapcsolat a konvolúció asszociativitása miatt is érvényes*.
2.  **Párhuzamos kapcsolás:**
    *   Az eredő rendszer súlyfüggvénye az egyes súlyfüggvények **összege**.
    *   $g_e(t) = g_1(t) + g_2(t)$.
    *   *Megjegyzés: Ez a kapcsolat a konvolúció disztributivitása miatt érvényes*.
	


### 41. Adja meg egy $g(t)$ súlyfüggvénnyel jellemzett rendszer $y(t)$ válaszát egy tetszőleges $u(t)$ gerjesztésre!

Egy SISO (Single-Input, Single-Output) LTI (Lineáris, Időinvariáns) rendszer esetén a **$y(t)$ válasz** (kimenet) a **$u(t)$ bemenet** (gerjesztés) és a rendszer **$g(t)$ súlyfüggvényének** (impulzusválaszának) **konvolúciójaként** adható meg.

A folytonos idejű (FI) konvolúció művelete a következő:
$$y(t) = u(t) * g(t) = \int_{-\infty}^{\infty} u(\tau) g(t - \tau) d\tau$$

Ez a reláció (a konvolúciós tétel) jelenti a lineáris, időinvariáns rendszerek kiemelt fontosságát, mivel a súlyfüggvény teljes mértékben jellemzi a rendszert.

### 42. Definiálja az átmeneti függvényt!

Az **átmeneti függvényt** ($v(t)$) (vagy egységugrás-választ) úgy definiáljuk, mint azt a választ, amelyet egy LTI rendszer a **Heaviside függvényre** ($h(t)$, vagy egységugrásra) adott válaszként szolgáltat.

*   Jelölése: $h(t) \to_{\Sigma} v(t)$.
*   Az átmeneti függvény jellemzi az egytárolós rendszerek dinamikai viselkedését, leírja a válasz "sebességét", valamint az energiatárolók "feltöltődését" és "kisülését".

### 43. Adja meg egy SISO LTI rendszer kimenet-bemenet viszonyát leíró differenciálegyenlet általános alakját!

Egy $n$-ed rendű, egy bemenetű és egy kimenetű (SISO), folytonos idejű (FI), lineáris, időinvariáns (LTI) rendszer gerjesztés-válasz kapcsolatát leíró differenciálegyenlet általános alakja a következő:

$$\sum_{l=0}^{n} a_l \frac{d^l y(t)}{d t^l} = \sum_{l=0}^{m} b_l \frac{d^l u(t)}{d t^l}$$

Kibontva:
$$a_n \frac{d^n y(t)}{d t^n} + a_{n-1} \frac{d^{n-1} y(t)}{d t^{n-1}} + \cdots + a_0 y(t) = b_m \frac{d^m u(t)}{d t^m} + \cdots + b_0 u(t)$$

A differenciálegyenlet rendjét ($n$) az **energiatárolók száma** szabja meg, és valós fizikai rendszerek esetében $m \leq n$. Az $a_l$ és $b_l$ együtthatók rendszerállandók, és nem függnek az időtől (időinvariáns rendszer).

### 44. Mi a karakterisztikus polinom?

A differenciálegyenlettel leírt SISO LTI rendszer elemzésénél a **homogén megoldás** ($y_H(t)$) keresésekor az $y_H(t) = e^{\lambda t}$ helyettesítés vezet a karakterisztikus polinomhoz.

A karakterisztikus polinom ($P_n(\lambda)$) a rendszer belső viselkedését írja le, és az $n$-ed rendű differenciálegyenlet homogén részéből származik.

A karakterisztikus polinom általános alakja $n$-ed rendű rendszer esetén:
$$P_n(\lambda) = a_n \lambda^n + a_{n-1} \lambda^{n-1} + \cdots + a_0 = 0$$

A homogén megoldást megadó **gyökök** ($\lambda$) megkeresése jelenti az analitikus megoldás kulcsát.

### 45. Definiálja az időállandót és mutassa meg, hogyan kapható(ak) meg a karakterisztikus polinomból!

Az **időállandó** ($\tau$) egy SISO LTI rendszer **dinamikai viselkedésének** leírására szolgál, különösen az egytárolós (elsőrendű) rendszerek esetében.

1.  **Egytárolós rendszer (n=1):**
    *   Karakterisztikus polinom: $a_1 \lambda + a_0 = 0$.
    *   Gyök (pólus): $\lambda = - \frac{a_0}{a_1}$.
    *   Az időállandó ($\tau$) a gyök (pólus) reciprokának negatívja:
        $$\tau = - \frac{1}{\lambda} = \frac{a_1}{a_0}$$.
    *   Jellemzi a válasz "sebességét". Egy $\tau$ időállandó alatt az átmeneti függvényben (egységugrásra adott válaszban) a végső érték **kb. $63\%$-a** valósul meg.

2.  **Többtárolós rendszer (n>1):**
    *   A karakterisztikus polinom minden egyes valós gyökéhez ($\lambda_i$) tartozik egy időállandó: $\tau_i = -1/\lambda_i$.
    *   A komplex konjugált gyökpárokhoz ($\sigma \pm j\omega$) szintén tartozik időállandó, amely a valós részből számítható: $\tau = -1/\sigma$.

### 46. Adja meg egy SISO LTI egytárolós rendszert leíró differenciálegyenlet általános alakját és az $y(t)$ válaszjel analitikus formuláját homogén megoldás esetén!

1.  **Differenciálegyenlet általános alakja (klasszikus modell, $n=1$, $m=0$):**
    $$a_1 \frac{d y(t)}{d t} + a_0 y(t) = b_0 u(t)$$.
    (Megjegyzés: A leguniverzálisabb alak $n=1, m=1$ lenne, de a fenti a klasszikus fizikai rendszerek modellezésére gyakran használt alak).

2.  **Homogén megoldás ($y_H(t)$) analitikus formulája:**
    A homogén egyenlet ($b_0 u(t) = 0$) megoldása az exponenciális függvény formájában keresendő.
    *   A karakterisztikus polinom gyöke: $\lambda = - a_0/a_1$.
    *   A homogén megoldás:
        $$y_H(t) = A e^{\lambda t} = A e^{-\frac{a_0}{a_1} t} = A e^{-\frac{t}{\tau}}$$
    *   Ahol $A$ egy állandó, amelyet a **kezdeti feltételekből** határozunk meg, és $\tau = a_1/a_0$ az időállandó.

### 47. Adja meg egy SISO LTI egytárolós rendszer átmeneti függvényének alakját!

Az átmeneti függvény ($v(t)$) a rendszer válasza az egységugrásra ($u(t) = h(t)$), **feltételezve, hogy a kezdeti feltételek nullák** ($y(0)=0$).

Az átmeneti függvény alakja (ahol $\tau$ az időállandó és $A_{tr} = b_0/a_0$ az átviteli tényező):
$$v(t) = A_{tr} \left( 1 - e^{-\frac{t}{\tau}} \right) = A_{tr} \left( 1 - e^{\lambda t} \right)$$
Ez azt írja le, ahogy a rendszer exponenciálisan közelíti a végső $A_{tr}$ értékét.

### 48. Mikor nevezünk alul-, és mikor túlcsillapítottnak egy kéttárolós rendszert? Hogyan függ ez a karakterisztikus polinom együtthatóitól?

A kéttárolós (másodrendű, $n=2$) rendszer viselkedése a **csillapítási tényezőtől** ($\delta$ vagy $\xi$) függ, amelyet a karakterisztikus polinom együtthatói határoznak meg.

A rendszer differenciálegyenletének normált alakja (másodrendű):
$$\frac{d^2 y(t)}{d t^2} + 2\delta\omega_0 \frac{d y(t)}{d t} + \omega_0^2 y(t) = \omega_0^2 f(u)$$
A karakterisztikus polinom gyökei:
$$\lambda_{1,2} = -\delta\omega_0 \pm \omega_0 \sqrt{\delta^2 - 1}$$

| Csillapítási tényező ($\delta$) | Név | Karakterisztikus gyökök ($\lambda_{1,2}$) | Rendszer válasza (pl. átmeneti f.) |
| :---: | :---: | :---: | :---: |
| **$\delta > 1$** | **Túlcsillapított** (Overdamped) | **Két valós** és különböző gyök ($\lambda_1, \lambda_2$). | Aperiodikus, lengés nélküli lecsengés. |
| **$\delta = 1$** | **Kritikusan csillapított** (Critically damped) | **Két egybeeső valós** gyök ($\lambda_1 = \lambda_2 = \sigma$). | Aperiodikus, a leggyorsabb lengésmentes lecsengés. |
| **$0 < \delta < 1$** | **Alulcsillapított** (Underdamped) | **Komplex konjugált gyökpár** ($\sigma \pm j\omega$). | Periodikus, **lengő** lecsengés (csillapított harmonikus rezgés). |
| **$\delta = 0$** | Csillapítatlan | Tiszta komplex konjugált gyökpár ($\pm j\omega_0$). | Állandó amplitúdójú, nem csillapodó lengés (stabilitás határa). |

### 49. Definiálja a csillapított sajátfrekvenciát és mutassa meg, hogyan kapható(ak) meg a karakterisztikus polinomból!

A **csillapított sajátfrekvencia** ($j$) (vagy $\omega$ a forrásokban) az alulcsillapított rendszerek (amikor $\delta < 1$) válaszában megjelenő **lengés körfrekvenciája** (radián/másodpercben).

Az alulcsillapított esetben a karakterisztikus polinom gyökpárja a következő alakú:
$$\lambda_{1,2} = \sigma \pm j \omega$$
ahol $\sigma = -\delta \omega_0$ (valós rész, a burkológörbe exponenciálisát adja) és $\omega$ a képzetes rész, ami a lengést írja le.

A csillapított sajátfrekvencia ($\omega$) kiszámítása a csillapítatlan sajátfrekvencia ($\omega_0$) és a csillapítási tényező ($\delta$) segítségével:
$$j = \omega = \omega_0 \sqrt{1 - \delta^2}$$.

### 50. Adja meg a csillapított és csillapítatlan sajátfrekvencia közötti kapcsolatot a csillapítási tényező felhasználásával!

A csillapított sajátfrekvencia ($j$) és a csillapítatlan sajátfrekvencia ($\omega_0$) közötti kapcsolatot a $\delta$ csillapítási tényező adja meg az alulcsillapított ($\delta < 1$) esetekben:
$$j = \omega_0 \sqrt{1 - \delta^2}$$.

### 51. Adja meg egy SISO LTI kéttárolós rendszert leíró differenciálegyenlet általános alakját és az $y(t)$ válaszjel analitikus formuláját homogén megoldás esetén!

1.  **Differenciálegyenlet általános alakja (klasszikus modell, $n=2$, $m=0$):**
    $$a_2 \frac{d^2 y(t)}{d t^2} + a_1 \frac{d y(t)}{d t} + a_0 y(t) = b_0 u(t)$$.

2.  **Homogén megoldás ($y_H(t)$) analitikus formulája:**
    A homogén megoldás alakja a karakterisztikus polinom gyökeinek természetétől (valósak vagy komplexek) függ.

    *   **Valós, különböző gyökök (Túlcsillapított, $\delta > 1$):**
        $$y_H(t) = A_1 e^{\lambda_1 t} + A_2 e^{\lambda_2 t}$$
        Vagy időállandók felhasználásával:
        $$y_H(t) = A_1 e^{- t / \tau_1} + A_2 e^{- t / \tau_2}$$.

    *   **Komplex konjugált gyökpár (Alulcsillapított, $0 < \delta < 1$):**
        A gyökök $\lambda_{1,2} = \sigma \pm j\omega$ alakúak.
        $$y_H(t) = e^{\sigma t} (B \cos(\omega t) + C \sin(\omega t))$$
        Vagy időállandóval ($\tau = -1/\sigma$):
        $$y_H(t) = e^{-t / \tau} (B \cos(\omega t) + C \sin(\omega t))$$.

    Az $A_i, B, C$ állandókat a kezdeti feltételekből határozzuk meg.

### 52. Adja meg egy SISO LTI kéttárolós rendszer átmeneti függvényének lehetséges alakjait és azok kapcsolatát a karakterisztikus polinom gyökeivel!

Az átmeneti függvény ($v(t)$) (a Heaviside függvényre adott válasz, null kezdeti feltételekkel) alakja függ a $\delta$ csillapítási tényezőtől, ami a karakterisztikus polinom gyökét határozza meg.

1.  **Túlcsillapított ($\delta > 1$, két valós pólus, $\lambda_1, \lambda_2$):**
    A válasz két exponenciális tag összegeként adódik (aperiodikus):
    $$v(t) = A_{tr} \left( 1 - A_1 e^{- t / \tau_1} + A_2 e^{- t / \tau_2} \right)$$
    (A forrás nem adja meg az $A_1, A_2$ paraméterek pontos képletét az $A_{tr}$-ből számolva az átmeneti függvényre, csak a homogén megoldásra, de az exponenciális lecsengés formáját írja le).

2.  **Alulcsillapított ($0 < \delta < 1$, komplex konjugált póluspár, $\sigma \pm j\omega$):**
    A válasz egy csillapított harmonikus lengés lesz, amely az $A_{tr}$ állandósult érték körül oszcillál:
    $$v(t) = A_{tr} \left[ 1 - e^{-\delta \omega_0 t} \frac{1}{\sqrt{1 - \delta^2}} \cos(\omega t + \phi) \right]$$
    (A forrásban szereplő szinuszos/koszinuszos alak az $e^{\sigma t}$ burkolóval: $v(t) = A_{tr} \left[ 1 - e^{-\delta \omega_0 t} \frac{1}{\sqrt{1 - \delta^2}} \left( \sqrt{1 - \delta^2} \cos(\omega t) + \delta \sin(\omega t) \right) \right]$, amely a képletet adja meg átrendezve:
    $$v(t) = A_{tr} \left( 1 - \frac{e^{-\delta\omega_0 t}}{\sqrt{1-\delta^2}} \left( \sqrt{1-\delta^2}\cos(\omega t) + \delta\sin(\omega t) \right) \right)$$.

### 53. Mutassa be a rezonancia jelenségét!

A **rezonancia jelensége** egy dinamikus rendszer viselkedésében jelentkezik, amikor a **gerjesztés frekvenciája** megegyezik a rendszer valamelyik **sajátfrekvenciájával**.

*   **Jelenség:** Ha egy (elsősorban kéttárolós) rendszert olyan **harmonikus jellel** ($u(t) = D \cos(\Omega t)$) gerjesztünk, amelynek $\Omega$ frekvenciája megegyezik a rendszer csillapított sajátfrekvenciájával ($j$), a kimenet amplitúdója **felerősödik**.
*   **Csillapítatlan eset ($\delta=0$):** Ha a csillapítás nulla, a rezonancia katasztrofális. A válasz amplitúdója **lineárisan növekszik a végtelenségig**. Ez azt jelenti, hogy a két energiatároló között mozgó energia mellett a rendszer folyamatosan gyűjti az energiát a gerjesztésből. Ez egy idealizált eset, mivel valós rendszerekben mindig van disszipáció.
*   **Alacsony csillapítás ($\delta \approx 0$):** Ha a csillapítás kicsi, az amplitúdó felerősödik (rezonancia csúcs), de nem nő a végtelenségig, mivel van energiadisszipáció.
*   **Rezonancia frekvencia:** A maximális felerősödés (rezonancia) frekvenciája nem pontosan a csillapítatlan sajátfrekvencia ($\omega_0$), hanem a **rezonanciafrekvencia** ($\omega_r$):
    $$\omega_r = \omega_0 \sqrt{1 - 2\delta^2}$$.

### 54. Adja meg egy periodikus függvény Fourier-sorfejtését és a függvényre vonatkozó Dirichlet-kritériumokat!

Egy $x(t)$ periodikus függvény ($x(t) = x(t + T_0)$) Fourier-sorfejtésének célja, hogy harmonikus szinuszok és koszinuszok (vagy komplex exponenciálisok) súlyozott összegeként állítsuk elő.

1.  **Komplex Fourier-sorfejtés:**
    $$x(t) = \sum_{k=-\infty}^{\infty} a_k e^{j k \omega_0 t}$$.
    Ahol $\omega_0 = 2\pi/T_0$ az alapharmonikus körfrekvenciája, és $a_k$ a $k$-adik komplex Fourier-együttható:
    $$a_k = \frac{1}{T_0} \int_{t_0}^{t_0+T_0} x(t, T_0) e^{-j k \omega_0 t} dt$$.

2.  **Dirichlet-kritériumok (feltételek):**
    A Fourier-sor akkor létezik (konvergens), ha a függvény kielégíti a Dirichlet-feltételeket:
    *   A függvénynek abszolút értelemben **integrálhatónak kell lennie** egy periódus felett:
        $$\int_{t_0}^{t_0+T_0} |x(t, T_0)| dt < \infty$$.
    *   Egy periódus alatt, bármilyen nyílt intervallumban, **véges számú minimummal és maximummal** kell rendelkeznie.
    *   Egy periódus alatt, bármilyen nyílt intervallumban, csak **véges számú szakadással** rendelkezhet.

### 55. Mit nevezünk egyenáramú komponensnek, illetve alap- és felharmonikusnak?

A Fourier-sorfejtésben szereplő összetevők (komplex vagy trigonometrikus alakban):

1.  **Egyenáramú (DC) komponens ($A_0$):**
    Ez a Fourier-sor **$k=0$ indexű tagja**. Megadja a jel egy periódusra vett **átlagát**.
    $$A_0 = a_0 = \frac{1}{T_0} \int_{t_0}^{t_0+T_0} x(t, T_0) dt$$.

2.  **Alapharmonikus (Alapfrekvencia):**
    Ez a jel **$k=1$ indexű tagja** a Fourier-sorban. Körfrekvenciája $\omega_0 = 2\pi/T_0$, ami a jel periódusidejéből adódik. Ez a legalacsonyabb frekvenciájú, ismétlődő összetevő.

3.  **Felharmonikusok:**
    Ezek a jel **$k > 1$ indexű tagjai** a Fourier-sorban. Körfrekvenciájuk az alapharmonikus frekvenciájának egész számú többszöröse: $k\omega_0$.

### 56. Definiálja egy $x(t)$ függvény Fourier-transzformáltját!

A Fourier-transzformáció (FT) aperiodikus jelek frekvenciatartománybeli reprezentációjára szolgál. A transzformált az $x(t)$ időtartománybeli jelből az $X(j\omega)$ frekvenciatartománybeli spektrumot (képet) állítja elő.

A **Fourier-transzformált** ($X(j\omega)$) definíciója:
$$X(j\omega) = \mathcal{F}\{x(t)\} = \int_{-\infty}^{\infty} x(t) e^{-j\omega t} dt$$.

Az inverz Fourier-transzformált:
$$x(t) = \mathcal{F}^{-1}\{X(j\omega)\} = \frac{1}{2\pi} \int_{-\infty}^{\infty} X(j\omega) e^{j\omega t} d\omega$$.

A transzformációhoz a jelnek teljesítenie kell a Dirichlet-feltételt, azaz abszolút integrálhatónak kell lennie: $\int_{-\infty}^{\infty} |x(t)| < \infty$.

### 57. Mi a Dirac delta impulzus, illetve a négyszögjel Fourier-transzformáltja?

1.  **Dirac delta impulzus ($\delta(t)$) Fourier-transzformáltja:**
    A Dirac delta impulzus ($\delta(t)$) Fourier-transzformáltja **1** (állandó, a frekvenciától független).
    $$\mathcal{F}\{\delta(t)\} = 1$$

2.  **Négyszögjel (rect(t)) Fourier-transzformáltja:**
    A négyszög impulzus (pl. rect($t$)) Fourier-transzformáltja a **sinc($f$) alakú** spektrum.
    (A forrás megadja a $rect(t)$ definícióját, de explicit képletet nem ad meg a Fourier-transzformáltjára, csak utal rá, hogy a spektruma $\text{sinc}(f)$ alakú).

### 58. Definiálja egy jel spektrumát! Mi az amplitúdó- és a fázisspektrum?

A spektrum egy jel frekvenciatartománybeli reprezentációja, melyet a Fourier-transzformált ($X(j\omega)$) ad meg. Mivel $X(j\omega)$ általában komplex függvény, két valós komponensre bontható:

$$X(j\omega) = |X(j\omega)| e^{j \angle X(j\omega)}$$.

1.  **Amplitúdóspektrum ($|X(j\omega)|$):**
    A Fourier-transzformált **abszolút értéke**. Megadja, hogy az egyes frekvenciákon milyen **erősséggel** (amplitúdóval) szerepelnek a harmonikus komponensek a jelben.

2.  **Fázisspektrum ($\angle X(j\omega)$):**
    A Fourier-transzformált **argumentuma/fázisa**. Megadja az egyes frekvenciakomponensek közötti **fázisviszonyokat** (fáziseltolást).

### 59. Mit nevezünk egy jel teljesítményspektrumának?

A teljesítményspektrum ($P(\omega)$ vagy $P(j\omega)$) (Power Spectral Density, PSD) egy jel frekvenciafüggvényében megadott teljesítményének vagy teljesítménysűrűségének leírása.

*   **A teljesítményspektrum** ($P(j\omega)$) egy adott frekvenciakomponens **teljesítményét** adja meg (kétoldalas spektrum esetén):
    $$P(j\omega) = |X(j\omega)|^2$$.
*   Ez egy **valós értékű** függvény.
*   Az $x(t)$ jel teljesítménye az időtartományban mért teljesítmény és a frekvenciatartományban mért teljesítmény egyenlő (Parseval-tétel).
*   **Teljesítménysűrűség ($S(f)$):** Egy frekvenciatartományra vett integrálja megadja az abba a tartományba eső frekvenciakomponensek teljesítményét.

### 60. Mi Parseval tétele?

**Parseval tétele** kimondja, hogy egy jel átlagteljesítménye vagy teljes energiája megegyezik azzal, ha a jel frekvenciakomponenseinek energiáját összegezzük/integráljuk.

1.  **Periodikus jelek (Fourier-sorfejtés) esetén (Átlagos teljesítmény):**
    Egy összetett periodikus jel átlagteljesítménye egyenlő a harmonikus komponensei átlagteljesítményének összegével.
    $$P_{T_0} = \frac{1}{T_0} \int_{t_0}^{t_0+T_0} |x(t)|^2 dt = \sum_{k=-\infty}^{\infty} |a_k|^2$$.

2.  **Aperiodikus jelek (Fourier-transzformáció) esetén (Teljes energia):**
    A jel teljes energiája egyenlő a spektrum abszolút értékének négyzetével vett integrállal:
    $$E_{\infty} = \int_{-\infty}^{\infty} |x(t)|^2 dt = \frac{1}{2\pi} \int_{-\infty}^{\infty} |X(j\omega)|^2 d\omega$$.

A tétel jelentősége, hogy a komplex Fourier-együtthatók ($a_k$) vagy a Fourier-transzformált ($X(j\omega)$) hordozzák magukban a jel teljes energiájára/teljesítményére vonatkozó információt.

#### 61. Adja meg a Fourier-transzformáció legalább 3 főbb tulajdonságát!

A folytonos idejű Fourier-transzformáció (FT) számos alapvető tulajdonsággal rendelkezik, amelyek megkönnyítik a jelek és rendszerek frekvenciatartománybeli vizsgálatát.

Három fő tulajdonság:

1.  **Linearitás (szuperpozíció elve):** Lineáris kombináció Fourier-transzformáltja a transzformáltak lineáris kombinációja.
    Ha $x_1(t) \leftrightarrow_{\mathcal{F}} X_1(j\omega)$ és $x_2(t) \leftrightarrow_{\mathcal{F}} X_2(j\omega)$, akkor:
    $$\alpha x_1(t) + \beta x_2(t) \leftrightarrow_{\mathcal{F}} \alpha X_1(j\omega) + \beta X_2(j\omega)$$.
2.  **Konvolúciós tétel:** Két jel időtartománybeli **konvolúciója** ($*$) a frekvenciatartományban a transzformáltak **szorzásának** felel meg.
    $$x_1(t) * x_2(t) \leftrightarrow_{\mathcal{F}} X_1(j\omega) X_2(j\omega)$$,.
3.  **Differenciálás az időtartományban:** Az időtartománybeli deriválás a frekvenciatartományban $j\omega$-val való szorzást eredményezi.
    $$\frac{dx(t)}{dt} \leftrightarrow_{\mathcal{F}} j\omega X(j\omega)$$,,. (Ez különösen fontos a differenciálegyenletek frekvenciatérbe való átírásához).

*(További tulajdonságok: Időbeli eltolás $x(t - t_0) \leftrightarrow_{\mathcal{F}} e^{-j\omega t_0} X(j\omega)$, Integrálás az időtartományban,, stb.)*

#### 62. Két időtartományban vett jel konvolúciója milyen műveletet jelent a két jel spektruma között?

Két jel ($x_1(t)$ és $x_2(t)$) időtartománybeli konvolúciója a frekvenciatartományban a két jel spektrumának ($X_1(j\omega)$ és $X_2(j\omega)$) **szorzását** jelenti.

Ez a Konvolúciós Tétel:
$$x_1(t) * x_2(t) \leftrightarrow_{\mathcal{F}} X_1(j\omega) \cdot X_2(j\omega)$$,.

Az LTI rendszerek vizsgálatánál ez kulcsfontosságú, mivel a válaszjel spektruma $Y(j\omega)$ megkapható a gerjesztőjel spektrumának $U(j\omega)$ és a rendszer frekvenciaátviteli függvényének $G(j\omega)$ szorzataként: $Y(j\omega) = U(j\omega) \cdot G(j\omega)$,,.

#### 63. Mi a frekvenciaátviteli függvény és mi a kapcsolata a súlyfüggvénnyel?

A **frekvenciaátviteli függvény** ($G(j\omega)$) egy SISO (Single-Input, Single-Output) LTI (Lineáris, Időinvariáns) rendszer frekvenciatartománybeli leírása,.

1.  **Definíció:** A frekvenciaátviteli függvény a rendszer kimenetének ($Y(j\omega)$) és bemenetének ($U(j\omega)$) Fourier-transzformáltjainak hányadosa, feltételezve nulla kezdeti feltételeket,,,:
    $$G(j\omega) = \frac{Y(j\omega)}{U(j\omega)}$$.
2.  **Jelentősége:** Leírja, hogy a rendszer a frekvencia függvényében a gerjesztés amplitúdóját $|G(j\omega)|$ mértékben erősíti, és fázisát $\angle G(j\omega)$-val tolja el,.
3.  **Kapcsolata a súlyfüggvénnyel ($g(t)$):** A frekvenciaátviteli függvény ($G(j\omega)$) a **súlyfüggvény ($g(t)$) Fourier-transzformáltja**.
    Mivel az időtartománybeli válasz $y(t) = u(t) * g(t)$, a konvolúciós tétel (62. kérdés) miatt a frekvenciatartományban ez szorzás: $Y(j\omega) = U(j\omega) \cdot G(j\omega)$,. Ebből következik, hogy $\mathcal{F}\{g(t)\} = G(j\omega)$.

#### 64. Vezesse le a frekvenciaátviteli függvény általános alakját egy LTI rendszert leíró általános differenciálegyenlet Fourier-transzformáltjából!

Egy SISO LTI rendszert leíró $n$-ed rendű differenciálegyenlet általános alakja (időtartományban),,:
$$\sum_{l=0}^{n} a_l \frac{d^l y(t)}{d t^l} = \sum_{l=0}^{m} b_l \frac{d^l u(t)}{d t^l}$$,,.

1.  **Fourier-transzformáció alkalmazása:** A Fourier-transzformáció linearitási tulajdonságát és a differenciálási tulajdonságot ($\mathcal{F} \{ d^l x(t)/dt^l \} = (j\omega)^l X(j\omega)$), alkalmazva a teljes egyenletre (feltételezve nulla kezdeti feltételeket):
    $$\mathcal{F} \left\{ \sum_{l=0}^{n} a_l \frac{d^l y(t)}{d t^l} \right\} = \mathcal{F} \left\{ \sum_{l=0}^{m} b_l \frac{d^l u(t)}{d t^l} \right\}$$.
2.  **Transzformált alak:**
    $$\sum_{i=0}^{n} a_i (j\omega)^i Y(j\omega) = \sum_{i=0}^{m} b_i (j\omega)^i U(j\omega)$$.
3.  **Kimenet ($Y(j\omega)$) és Bemenet ($U(j\omega)$) szétválasztása:** Kiemeljük $Y(j\omega)$-t a bal oldalon és $U(j\omega)$-t a jobb oldalon:
    $$Y(j\omega) \left( a_n (j\omega)^n + \cdots + a_0 \right) = U(j\omega) \left( b_m (j\omega)^m + \cdots + b_0 \right)$$.
    $$Y(j\omega) \sum_{i=0}^{n} a_i (j\omega)^i = U(j\omega) \sum_{i=0}^{m} b_i (j\omega)^i$$.
4.  **Frekvenciaátviteli függvény ($G(j\omega)$) meghatározása:** A frekvenciaátviteli függvény a transzformált kimenet és bemenet hányadosa:
    $$G(j\omega) = \frac{Y(j\omega)}{U(j\omega)} = \frac{\sum_{i=0}^{m} b_i (j\omega)^i}{\sum_{i=0}^{n} a_i (j\omega)^i} = \frac{P_m(j\omega)}{Q_n(j\omega)}$$,,,.

#### 65. Mutassa be a Bode-diagramot! Hogyan adjuk meg az erősítés értékét Decibelben?

A **Bode-diagram** a frekvenciaátviteli függvény ($G(j\omega)$) amplitúdó- és fáziskarakterisztikájának ábrázolására szolgál,.

**A Bode-diagram részei:**

1.  **Vízszintes tengely ($\omega$):** A körfrekvencia (radián/másodpercben) logaritmikus léptékben van ábrázolva,. Egy lépték (egy nagyságrend) a **dekád**,.
2.  **Amplitúdókarakterisztika ($|G(j\omega)|_{dB}$):** Az erősítés mértéke, amelyet **decibelben (dB)** fejezünk ki,.
3.  **Fáziskarakterisztika ($\angle G(j\omega)$):** A fázistolás mértéke, amelyet lineáris tengelyen ábrázolunk (gyakran fokban),.

**Erősítés megadása Decibelben (dB):**

A Decibel (dB) logaritmikus mértékegység, amelyet eredetileg teljesítmények arányának kifejezésére használtak, 10-es szorzóval. Amplitúdó (erősítés) esetén, mivel a teljesítmény az amplitúdó négyzetével arányos, a szorzó 20:

$$\mathbf{G(j\omega)_{dB} = 20 \cdot \log_{10} |G(j\omega)|}$$,.

Példák:
*   Ha az erősítés $|G(j\omega)| = 100$, akkor $G_{dB} = 40$ dB.
*   Ha az erősítés $|G(j\omega)| = 1$ (vagyis nincs se erősítés, se gyengítés), akkor $G_{dB} = 0$ dB.
*   Ha az erősítés $|G(j\omega)| = 0.1$ (gyengítés), akkor $G_{dB} = -20$ dB.

#### 66. Mutassa be a négy elemi Bode-diagramot!

Egy LTI rendszer átviteli függvénye ($G(j\omega)$) a pólusoktól és zérusoktól függő, sorosan kapcsolódó **négy elemi rész** szorzatára bontható,,,. A szorzás a logaritmikus dB tartományban összeadást jelent, így a teljes Bode-diagram az elemi diagramok összegeként áll elő.

1.  **Erősítés (Arányos tag, $K$):** $G_1(j\omega) = K$.
    *   **Amplitúdó:** Állandó érték: $K_{dB} = 20 \cdot \log_{10} K$.
    *   **Fázis:** $0^{\circ}$.
2.  **Nulla értékű pólusok/zérusok ($1/(j\omega)^\nu$ tag):** $G_2(j\omega) = (j\omega)^{-\nu}$.
    *   **Amplitúdó:** $\nu$-ször $**-20 \text{ dB/dekádos}**$ csökkenés (egyenes). (Ha $\nu < 0$, akkor növekszik: differenciáló tag).
    *   **Fázis:** $\nu$-ször **$-90^{\circ}$ fáziskésleltetés**.
3.  **Valós gyökök (PT1 tagok):** Elsőrendű, egytárolós tagok. Például egy pólus a nevezőben: $G_3(j\omega) = \frac{1}{\tau j\omega + 1}$ vagy $G_3(j\omega) = \tau j\omega + 1$.
    *   **Amplitúdó:** Alacsony frekvencián $0$ dB. A $\omega_b = 1/\tau$ **törésponti frekvenciánál** a meredekség megváltozik $\pm 20 \text{ dB/dekáddal}$. A $\omega_b$ frekvencián a pontos érték $-3 \text{ dB}$.
    *   **Fázis:** $0^{\circ}$-tól $\pm 90^{\circ}$-ig változik a törésponti frekvencia körül.
4.  **Komplex konjugált gyökpárok (PT2 tagok):** Másodrendű tagok (lengő tagok), amelyek a másodrendű rendszerek csillapított viselkedését írják le.
    *   **Amplitúdó:** Alacsony frekvencián $0$ dB. A $\omega_0$ körüli frekvenciákon a meredekség **$\pm 40 \text{ dB/dekáddal}**$ változik. Ha a csillapítás ($\delta$) kicsi ($\delta < 1$), **rezonanciacsúcs** jelenhet meg.
    *   **Fázis:** $0^{\circ}$-tól $\pm 180^{\circ}$-ig változik a $\omega_0$ frekvencia körül.

#### 67. Adja meg az ideális szűrők négy alapváltozatának karakterisztikáját!

Az ideális szűrők gyakorlatban nem megvalósíthatóak, de elméletben a jelölt frekvenciatartományokat $G(j\omega)=1$ erősítéssel áteresztik, míg a zárási tartományokat $G(j\omega)=0$ erősítéssel blokkolják. Legyen $\omega_b$ a törésponti frekvencia.

| Típus | Amplitúdókarakterisztika ($G(j\omega)$) | Jellemzők |
| :---: | :---: | :---: |
| **Aluláteresztő szűrő (LPF)** | $G(j\omega) = \begin{cases} 1 & \omega < \omega_b \\ 0 & \omega > \omega_b \end{cases}$ | A magas frekvenciás komponenseket szűri ki. |
| **Felüláteresztő szűrő (HPF)** | $G(j\omega) = \begin{cases} 0 & \omega < \omega_b \\ 1 & \omega > \omega_b \end{cases}$ | Az alacsony frekvenciás komponenseket (pl. DC szintet) szűri ki. |
| **Sáváteresztő szűrő (BPF)** | $G(j\omega) = \begin{cases} 1 & \omega_a < \omega < \omega_b \\ 0 & \text{egyébként} \end{cases}$ | Egy adott frekvenciasávot megtart. |
| **Sávzáró szűrő (BSF)** | $G(j\omega) = \begin{cases} 0 & \omega_a < \omega < \omega_b \\ 1 & \text{egyébként} \end{cases}$ | Egy adott frekvenciasávot (pl. zajt) kiszűr. |

#### 68. Adja meg az elsőfokú analóg aluláteresztő szűrő frekvenciaátviteli függvényét és Bode-diagramját!

Az elsőfokú analóg aluláteresztő szűrő (LPF) frekvenciaátviteli függvénye egy arányos, egytárolós, elsőrendű tag (PT1 pólus). Például egy RC kör kimenete a kondenzátoron mérve.

1.  **Frekvenciaátviteli függvény ($G_{LP}(j\omega)$):**
    $$G_{LP}(j\omega) = \frac{1}{\tau j\omega + 1} = \frac{1}{1 + j \frac{\omega}{\omega_b}} = \frac{\omega_b}{j\omega + \omega_b}$$,.
    Ahol $\tau$ az időállandó, és $\omega_b = 1/\tau$ a törésponti frekvencia,.

2.  **Bode-diagram (Aszimptotikus közelítés):**
    *   **Amplitúdókarakterisztika ($|G_{LP}(j\omega)|_{dB}$):**
        *   $\omega \ll \omega_b$: Áteresztési tartomány, az erősítés $\approx 0$ dB.
        *   $\omega = \omega_b$: Az erősítés $\approx -3$ dB,.
        *   $\omega \gg \omega_b$: Zárási tartomány, a meredekség **$-20$ dB/dekád**.
    *   **Fáziskarakterisztika ($\angle G_{LP}(j\omega)$):**
        *   $\omega \ll \omega_b$: $\approx 0^{\circ}$.
        *   $\omega = \omega_b$: $\approx -45^{\circ}$.
        *   $\omega \gg \omega_b$: $\approx -90^{\circ}$ (fáziskésleltetés).

#### 69. Adja meg az elsőfokú analóg felüláteresztő szűrő frekvenciaátviteli függvényét és Bode-diagramját!

Az elsőfokú analóg felüláteresztő szűrő (HPF) frekvenciaátviteli függvénye egy differenciáló jellegű tag. Például egy RC kör kimenete az ellenálláson mérve.

1.  **Frekvenciaátviteli függvény ($G_{HP}(j\omega)$):**
    $$G_{HP}(j\omega) = \frac{j\omega/\omega_b}{1 + j\omega/\omega_b} = \frac{j\omega}{j\omega + \omega_b}$$,.
    Ahol $\omega_b = 1/\tau$ a törésponti frekvencia.

2.  **Bode-diagram (Aszimptotikus közelítés):**
    *   **Amplitúdókarakterisztika ($|G_{HP}(j\omega)|_{dB}$):**
        *   $\omega \ll \omega_b$: Zárási tartomány, a meredekség **$+20$ dB/dekád** (differenciáló jelleg).
        *   $\omega = \omega_b$: Az erősítés $\approx -3$ dB.
        *   $\omega \gg \omega_b$: Áteresztési tartomány, az erősítés $\approx 0$ dB.
    *   **Fáziskarakterisztika ($\angle G_{HP}(j\omega)$):**
        *   $\omega \ll \omega_b$: $\approx +90^{\circ}$.
        *   $\omega = \omega_b$: $\approx +45^{\circ}$.
        *   $\omega \gg \omega_b$: $\approx 0^{\circ}$.

#### 70. Adja meg az egyszerű analóg sáváteresztő szűrő frekvenciaátviteli függvényét és Bode-diagramját!

Az egyszerű sáváteresztő szűrő (BPF) megvalósítható egy elsőfokú felüláteresztő (HPF) és egy elsőfokú aluláteresztő (LPF) szűrő **soros kapcsolásával**, ahol a HPF törésponti frekvenciája ($\omega_{b1}$) alacsonyabb, mint az LPF törésponti frekvenciája ($\omega_{b2}$).

1.  **Frekvenciaátviteli függvény ($G_{BP}(j\omega)$):**
    A soros kapcsolás miatt az eredő átviteli függvény az egyedi átviteli függvények szorzata,:
    $$G_{BP}(j\omega) = G_{HP}(j\omega) \cdot G_{LP}(j\omega)$$.
    $$G_{BP}(j\omega) = \frac{j\omega}{j\omega + \omega_{b1}} \cdot \frac{\omega_{b2}}{j\omega + \omega_{b2}} = \frac{j\omega \cdot \omega_{b2}}{(j\omega + \omega_{b1})(j\omega + \omega_{b2})}$$.

2.  **Bode-diagram (Aszimptotikus közelítés):**
    *   **Alacsony frekvencián ($\omega \ll \omega_{b1}$):** A HPF dominál, a meredekség **$+20 \text{ dB/dekád}$**. A fázis $0^{\circ}$-tól $90^{\circ}$-ig emelkedik.
    *   **Köztes frekvencián ($\omega_{b1} < \omega < \omega_{b2}$):** A HPF már átereszt, az LPF még nem szűr, így a meredekség $0 \text{ dB/dekád}$ (vagyis az erősítés közel állandó, áteresztő sáv).
    *   **Magas frekvencián ($\omega \gg \omega_{b2}$):** Az LPF dominál, a meredekség **$-20 \text{ dB/dekád}$**. A fázis $-90^{\circ}$ felé közelít.
	


#### 71. Adja meg az RC kört leíró differenciálegyenletet (ha a kimenet a kondenzátoron eső feszültség), az azt jellemző karakterisztikus polinomot, a rendszer időállandóját, frekvenciaátviteli függvényét és Bode-diagramját!

Az RC kör egy SISO LTI **egytárolós** (elsőrendű) rendszermodell. Feltételezzük, hogy $u(t) = U_{be}(t)$ a bemeneti feszültség, és $y(t) = U_C(t)$ a kondenzátoron eső feszültség a kimenet.

1.  **Differenciálegyenlet leírása:**
    A Kirchhoff második törvénye (huroktörvény) alapján:
    $$U_{be}(t) = U_R(t) + U_C(t)$$
    Tudva, hogy $U_R(t) = R \cdot I(t)$ és $I(t) = C \frac{d U_C(t)}{d t}$, behelyettesítve a differenciálegyenlet a következő:
    $$\mathbf{R C \frac{d U_C(t)}{d t} + U_C(t) = U_{be}(t)}$$
    Ez megfelel az általános elsőrendű LTI modellnek: $a_1 \frac{d y(t)}{d t} + a_0 y(t) = b_0 u(t)$, ahol $a_1=RC$, $a_0=1$, $b_0=1$.

2.  **Karakterisztikus polinom:**
    A homogén egyenletből ($R C \frac{d U_C(t)}{d t} + U_C(t) = 0$) az $y_H(t) = e^{\lambda t}$ helyettesítéssel kapható meg.
    $$\mathbf{R C \lambda + 1 = 0}$$

3.  **Időállandó ($\tau$):**
    A karakterisztikus polinom gyöke (pólusa) $\lambda = -1/(RC)$. Az időállandó ennek negatív reciproka:
    $$\mathbf{\tau = RC} \quad \text{[s]}$$
    Az időállandó (vagy $\tau$) jellemzi a válasz "sebességét".

4.  **Frekvenciaátviteli függvény ($G(j\omega)$):**
    A differenciálegyenlet Fourier-transzformálásával (vagy impedanciákkal, ahol a kondenzátor impedanciája $Z_C = 1/(j\omega C)$):
    $$R C (j\omega) U_C(j\omega) + U_C(j\omega) = U_{be}(j\omega)$$
    A frekvenciaátviteli függvény $G(j\omega) = \frac{U_C(j\omega)}{U_{be}(j\omega)}$:
    $$\mathbf{G(j\omega) = \frac{1}{R C \cdot j\omega + 1} = \frac{1}{1 + j \frac{\omega}{\omega_b}}}$$
    Ahol $\omega_b = 1/(RC) = 1/\tau$ a törésponti frekvencia. Mivel az alacsony frekvenciákat engedi át, ez egy **aluláteresztő szűrő** (LPF).

5.  **Bode-diagram:**
    *   **Amplitúdókarakterisztika** ($|G(j\omega)|_{dB}$):
        *   Alacsony frekvencián ($\omega \ll \omega_b$): az erősítés $\approx 0$ dB.
        *   A $\omega_b$ törésponti frekvenciánál az erősítés $-3$ dB.
        *   Magas frekvencián ($\omega \gg \omega_b$): a meredekség **$-20$ dB/dekád**.
    *   **Fáziskarakterisztika** ($\angle G(j\omega)$):
        *   Alacsony frekvencián $\approx 0^{\circ}$.
        *   A törésponti frekvencián $\approx -45^{\circ}$.
        *   Magas frekvencián $\approx -90^{\circ}$ felé közelít.

#### 72. Adja meg az RLC kört leíró differenciálegyenletet (ha a kimenet a kondenzátoron eső feszültség), az azt jellemző karakterisztikus polinomot, a rendszer időállandóját és sajátfrekvenciáját, frekvenciaátviteli függvényét és Bode-diagramját!

Az RLC kör egy SISO LTI **kéttárolós** (másodrendű) rendszer. Feltételezzük, hogy $u(t) = U_{be}(t)$ a bemeneti feszültség, és $y(t) = U_C(t)$ a kondenzátoron eső feszültség a kimenet.

1.  **Differenciálegyenlet leírása:**
    A Kirchhoff második törvénye szerint $U_{be}(t) = U_L(t) + U_R(t) + U_C(t)$.
    Mivel $U_L(t) = L \frac{d I(t)}{d t}$, $U_R(t) = R \cdot I(t)$ és $I(t) = C \frac{d U_C(t)}{d t}$, a differenciálegyenlet a következő:
    $$\mathbf{L C \frac{d^2 U_C(t)}{d t^2} + R C \frac{d U_C(t)}{d t} + U_C(t) = U_{be}(t)}$$
    Ez megfelel az általános másodrendű LTI modellnek: $a_2 \frac{d^2 y(t)}{d t^2} + a_1 \frac{d y(t)}{d t} + a_0 y(t) = b_0 u(t)$.

2.  **Karakterisztikus polinom:**
    A homogén egyenletből kapott polinom (a $\lambda$ helyettesítéssel):
    $$\mathbf{L C \lambda^2 + R C \lambda + 1 = 0}$$

3.  **Időállandó és Sajátfrekvencia:**
    A karakterisztikus polinom normált alakjából: $\lambda^2 + 2\delta\omega_0 \lambda + \omega_0^2 = 0$.
    *   **Csillapítatlan sajátfrekvencia ($\omega_0$):** A normált egyenletben a nulladrendű tag adja $\omega_0^2$-et, ami a mi esetünkben $1/(LC)$.
        $$\mathbf{\omega_0 = \frac{1}{\sqrt{LC}}} \quad \text{[rad/s]}$$
    *   **Csillapítási tényező ($\delta$):** A normált egyenletben az elsőrendű tag adja a $2\delta\omega_0$ értéket.
        $$\mathbf{\delta = \frac{R C}{2 \sqrt{L C}}} = \frac{R}{2} \sqrt{\frac{C}{L}}$$
    *   **Időállandó ($\tau$):** Az időállandó (a bemenet burkológörbéjének időállandója, alulcsillapított esetben) a valós részből kapható meg: $\sigma = -\delta \omega_0$.
        $$\mathbf{\tau = \frac{1}{\delta \omega_0} = \frac{2L}{R}}$$

4.  **Frekvenciaátviteli függvény ($G(j\omega)$):**
    A differenciálegyenlet Fourier-transzformálásával, feltételezve nulla kezdeti feltételeket, kapjuk:
    $$\mathbf{G(j\omega) = \frac{1}{L C (j\omega)^2 + R C (j\omega) + 1}}$$
    Vagy a sajátfrekvencia paraméterekkel kifejezve (LPF jellegű):
    $$\mathbf{G(j\omega) = \frac{\omega_0^2}{(j\omega)^2 + 2\delta\omega_0 (j\omega) + \omega_0^2}}$$

5.  **Bode-diagram:**
    *   **Amplitúdókarakterisztika** ($|G(j\omega)|_{dB}$):
        *   Alacsony frekvencián ($\omega \ll \omega_0$): Áteresztési tartomány, $\approx 0$ dB.
        *   Magas frekvencián ($\omega \gg \omega_0$): Zárási tartomány, a meredekség **$-40$ dB/dekád**.
        *   Ha a **csillapítás kicsi ($\delta < 1$):** a $\omega_0$ frekvencia közelében **rezonanciacsúcs** jelenik meg (ami a rezonanciafrekvencia, $\omega_r$, közelében van).
    *   **Fáziskarakterisztika** ($\angle G(j\omega)$):
        *   $0^{\circ}$-ról indul, a $\omega_0$ körül esik.
        *   Magas frekvencián **$-180^{\circ}$** felé közelít.

#### 73. Definiálja egy jel két-, illetve egyoldalas Laplace-transzformáltját!

A Laplace-transzformáció (LT) célja olyan jelek vizsgálata, amelyek nem feltétlenül elégítik ki a Fourier-transzformáció Dirichlet-feltételét, különösen a rendszerek **átmeneti jelenségeinek** elemzése. Az FT-t egy exponenciális burkolóval ($e^{-\sigma t}$) terjesztik ki, bevezetve az $s = \sigma + j\omega$ Laplace-operátort.

1.  **Kétoldalas Laplace-transzformált ($\mathcal{L}$):**
    A kétoldalas transzformáció az egész időtartományra ($t \in (-\infty, \infty)$) értelmezett.
    $$\mathbf{X(s) = \mathcal{L}\{x(t)\} = \int_{-\infty}^{\infty} x(t) e^{-st} dt}$$
    Ahol $s = \sigma + j\omega$. Ez a transzformáció csak a **konvergencia tartományban (ROC)** érvényes.

2.  **Egyoldalas Laplace-transzformált ($\mathcal{L}_{+}$):**
    Az egyoldalas (vagy jobboldali) transzformációt olyan jelekre használják, amelyek **belépő jelek** ($x(t)=0$, ha $t<0$). Ez a rendszer nullánál kezdődő gerjesztésének vizsgálatára szolgál.
    $$\mathbf{X_{+}(s) = \mathcal{L}_{+}\{x(t)\} = \int_{0^{-}}^{\infty} x(t) e^{-st} dt}$$
    A $0^{-}$ alsó határ biztosítja, hogy a $t=0$-ban bekövetkező ugrásokat is figyelembe vegye. Az egyoldalas transzformáció során a deriválási és integrálási tulajdonságoknál **megjelennek a kezdeti feltételek**.

#### 74. Adja meg a Laplace-transzformáció legalább 3 főbb tulajdonságát!

A Laplace-transzformáció számos tulajdonsággal rendelkezik, amelyek megkönnyítik a differenciálegyenletek megoldását algebrai műveletekkel.

1.  **Linearitás:** A transzformáció lineáris művelet, azaz a lineáris kombináció transzformáltja a transzformáltak lineáris kombinációja.
    $$\mathcal{L}\{\alpha x_1(t) + \beta x_2(t)\} = \alpha X_1(s) + \beta X_2(s)$$
2.  **Konvolúciós tétel:** Két jel időtartománybeli konvolúciója ($*$) az operátortartományban a transzformáltak **szorzásának** felel meg.
    $$\mathcal{L}\{x_1(t) * x_2(t)\} = X_1(s) \cdot X_2(s)$$
3.  **Differenciálás az időtartományban (Egyoldalas LT):** Az $n$-edik derivált transzformáltja:
    $$\mathcal{L}\left\{\frac{d x(t)}{d t}\right\} = s X(s) - x(0^{+})$$
    A magasabb rendű deriváltaknál megjelennek a $t=0^+$ időpontbeli kezdeti feltételek. (Nulla kezdeti feltétel esetén $\mathcal{L}\{\frac{d x(t)}{d t}\} = s X(s)$).

*(További tulajdonságok: Időbeli eltolás $\mathcal{L}\{x(t - t_0)\} = e^{-st_0} X(s)$, Eltolás az $s$-tartományban $\mathcal{L}\{e^{s_0 t} x(t)\} = X(s-s_0)$).*

#### 75. Mi az átviteli függvény és mi a kapcsolata a súlyfüggvénnyel?

Az átviteli függvény az LTI rendszerek Laplace-operátor (vagy $s$) tartománybeli leírása.

1.  **Átviteli függvény ($G(s)$) definíciója:**
    Az átviteli függvény a rendszer kimenetének ($Y(s)$) és bemenetének ($U(s)$) Laplace-transzformáltjainak hányadosa, **feltételezve, hogy a kezdeti feltételek nullák** ($E(s)=0$):
    $$\mathbf{G(s) = \frac{Y(s)}{U(s)}}$$
    $$Y(s) = U(s) \cdot G(s)$$
2.  **Kapcsolata a súlyfüggvénnyel ($g(t)$):**
    Mivel az időtartománybeli válasz a konvolúciós tétel alapján $y(t) = u(t) * g(t)$, és a konvolúció a Laplace-transzformációval szorzássá alakul, a Laplace-transzformáció alkalmazásával kapjuk, hogy:
    $$\mathcal{L}\{y(t)\} = \mathcal{L}\{u(t) * g(t)\} \quad \Rightarrow \quad Y(s) = U(s) \cdot G(s)$$
    Tehát az átviteli függvény ($G(s)$) a **súlyfüggvény ($g(t)$) Laplace-transzformáltja**.

#### 76. Vezesse le az átviteli függvény általános alakját egy LTI rendszert leíró általános differenciálegyenlet Laplace-transzformáltjából!

Egy $n$-ed rendű SISO LTI rendszert leíró általános differenciálegyenlet:
$$\sum_{i=0}^{n} a_i \frac{d^i y(t)}{d t^i} = \sum_{i=0}^{m} b_i \frac{d^i u(t)}{d t^i}$$

1.  **Laplace-transzformáció alkalmazása:** Mivel a deriválás az $s$-tartományban $s$-sel való szorzásnak felel meg (nulla kezdeti feltételek mellett), transzformáljuk az egyenletet:
    $$\mathcal{L} \left\{ \sum_{i=0}^{n} a_i \frac{d^i y(t)}{d t^i} \right\} = \mathcal{L} \left\{ \sum_{i=0}^{m} b_i \frac{d^i u(t)}{d t^i} \right\}$$
    $$\sum_{i=0}^{n} a_i s^i Y(s) = \sum_{i=0}^{m} b_i s^i U(s)$$
2.  **Kiemelés és átviteli függvény meghatározása:**
    $$Y(s) \sum_{i=0}^{n} a_i s^i = U(s) \sum_{i=0}^{m} b_i s^i$$
    Az átviteli függvény $G(s) = \frac{Y(s)}{U(s)}$ a két polinom hányadosa:
    $$\mathbf{G(s) = \frac{\sum_{i=0}^{m} b_i s^i}{\sum_{i=0}^{n} a_i s^i} = \frac{P_m(s)}{Q_n(s)}}$$
    Ahol $P_m(s)$ a számláló polinom (a bemenet deriváltjaiból), $Q_n(s)$ pedig a nevező polinom (a kimenet deriváltjaiból).

#### 77. Adja meg az átviteli függvény fontosabb alakjait! Miket nevezünk zérusoknak és pólusoknak?

Az átviteli függvénynek több alakja is használatos a rendszeranalízisben, mindegyik más információt emel ki.

1.  **Polinom/Polinom (Koeffíciens) Alak:** A differenciálegyenletből származtatott standard alak:
    $$G(s) = \frac{b_m s^m + b_{m-1} s^{m-1} + \cdots + b_0}{a_n s^n + a_{n-1} s^{n-1} + \cdots + a_0}$$
    A nevezőben szereplő polinom ($Q_n(s)$) a **karakterisztikus polinom**.

2.  **Zérus-Pólus-Erősítés (ZPK) vagy Gyöktényezős Alak:** A számláló és a nevező polinomok gyöktényezős felbontásával adódik:
    $$G(s) = k \frac{(s - z_1)(s - z_2) \cdots (s - z_m)}{(s - p_1)(s - p_2) \cdots (s - p_n)}$$
    Ahol $k = b_m/a_n$ az erősítés.

3.  **Időállandós Alak:** A $G(s)$ alakja, amelyből az első- és másodrendű tárolók időállandói azonnal leolvashatók:
    $$G(s) = A \frac{(\tau_1 s + 1)(\tau_2 s + 1) \cdots}{(\mathbf{T_1 s + 1})(\mathbf{T_2 s + 1}) \cdots}$$
    Ahol $A = b_0/a_0$ az átviteli tényező (DC erősítés), és $T_i$ a pólusokból származó időállandó (pl. $T_i = -1/p_i$).

**Zérusok és Pólusok Definíciója:**

*   **Zérusok ($z_i$):** A számláló polinom ($P_m(s)$) gyökei. A frekvenciák (az $s$-síkon), ahol az **átviteli függvény értéke nulla**: $G(z_i) = 0$.
*   **Pólusok ($p_i$):** A nevező polinom ($Q_n(s)$), azaz a **karakterisztikus polinom** gyökei. A frekvenciák, ahol az **átviteli függvény értéke végtelen**: $G(p_i) = \infty$. A pólusok egyértelműen leírják a rendszer **dinamikai viselkedését** és a stabilitását.

#### 78. Mikor arányos, integráló, illetve differenciáló jellegű egy FI LTI rendszer?

Egy FI LTI rendszer jellege a frekvenciaátviteli függvényében (vagy átviteli függvényében) a **nulla frekvencián lévő pólusok és zérusok számától** ($\nu$) függ, melyek a $\frac{1}{s^\nu}$ vagy $\frac{1}{(j\omega)^\nu}$ tagban jelennek meg.

A $G(s)$ átviteli függvény egyszerűsített általános alakjában:

1.  **Arányos (Proporcionális, "P") jelleg (PT0, PT1, PT2, stb.):**
    *   A nulla értékű pólusok/zérusok száma $\mathbf{\nu = 0}$.
    *   A rendszer állandósult állapotban (DC, $\omega \to 0$) **véges, nullától eltérő erősítéssel** rendelkezik.
    *   Példa: $G(s) = A / (T s + 1)$ (PT1 tag).

2.  **Integráló ("I") jelleg (I0, IT1, stb.):**
    *   A $\mathbf{\nu > 0}$. Ez azt jelenti, hogy a nevezőben $s$ (vagy $j\omega$) szerepel a nulla frekvencián (pólus van a nullában).
    *   Integráló jellegű rendszerek **folyamatosan növekedő választ** adnak korlátos bemenetre.
    *   Példa: $G(s) = A/s$ (Ideális integrátor).

3.  **Differenciáló ("D") jelleg (D0, DT1, stb.):**
    *   A $\mathbf{\nu < 0}$. Ez azt jelenti, hogy a számlálóban $s$ (vagy $j\omega$) szerepel a nulla frekvencián (zérus van a nullában).
    *   A rendszer a bemeneti jel változási sebességére érzékeny.
    *   Példa: $G(s) = T s$ (Ideális differenciátor), ami önmagában nem valósítható meg, mert $m > n$.

#### 79. Adja meg FI LTI rendszer BIBO stabilitásának kritériumát a rendszer súlyfüggvényét, illetve az átviteli függvényét felhasználva!

A **BIBO (Bounded Input Bounded Output)** stabilitás kritériuma (Gerjesztés-Válasz, GV stabilitás) azt jelenti, hogy a rendszer korlátos bemenetre ($|u(t)| < B$) korlátos választ ad.

1.  **Súlyfüggvény ($g(t)$) felhasználásával (Időtartományban):**
    Az LTI rendszer akkor BIBO stabil, ha a **súlyfüggvénye abszolút integrálható**:
    $$\mathbf{\int_{-\infty}^{\infty} |g(\tau)| d\tau < \infty}$$
    Diszkrét esetben: $\sum_{i=-\infty}^{\infty} |g[i]| < \infty$.

2.  **Átviteli függvény ($G(s)$) felhasználásával ($s$-tartományban):**
    Egy LTI rendszer akkor BIBO stabil, ha az átviteli függvényének **összes pólusa** ($p_i$) a komplex $s$-sík **bal oldali félsíkjában** (az $\text{Re}\{s\} < 0$ tartományban) helyezkedik el.
    *   A pólusok valós részeinek negatívnak kell lenniük: $\mathbf{\text{Re}\{p_i\} < 0}$ minden $i$-re.
    *   Ha a pólusok a képzetes tengelyen vannak ($\text{Re}\{p_i\} = 0$, pl. $\pm j\omega$), a rendszer **stabilis**, de nem aszimptotikusan stabil.

#### 80. Írja le két SISO LTI rendszer soros és párhuzamos kapcsolását azok átviteli függvényének felhasználásával!

Legyen $G_1(s)$ és $G_2(s)$ a két SISO LTI rendszer átviteli függvénye.

1.  **Soros kapcsolás (Kaszkád):**
    *   A két rendszer kimenetei egymás után következnek.
    *   Az eredő átviteli függvény ($G_e(s)$) az egyes átviteli függvények **szorzata**:
        $$\mathbf{G_e(s) = G_1(s) \cdot G_2(s)}$$
    *   Mivel a frekvenciaátviteli függvény a súlyfüggvény Fourier-transzformáltja, és a súlyfüggvények konvolúciója a frekvenciatérben szorzásnak felel meg, ez a reláció logikus.

2.  **Párhuzamos kapcsolás:**
    *   A két rendszer azonos bemenetről dolgozik, és a kimeneteik összeadódnak.
    *   Az eredő átviteli függvény ($G_e(s)$) az egyes átviteli függvények **összege**:
        $$\mathbf{G_e(s) = G_1(s) + G_2(s)}$$
    *   Ez a kapcsolat a konvolúció disztributivitásából is levezethető.

#### 81. Mi a mintavételi tétel?

A **Mintavételi Tétel (Shannon-tétel)** alapvető fontosságú a folytonos (analóg) jelek diszkrét idejű jelekké (digitális jelekké) alakításakor.

*   **Definíció:** Ha egy jelben előforduló legnagyobb frekvenciájú komponens frekvenciája ($f_{max}$, más forrásokban $B$ vagy $W$) kisebb, mint a **mintavételi frekvencia ($f_s$) fele**, akkor a mintavételezés **nem okoz információveszteséget**.
*   **Feltétel:** A mintavételi frekvenciának legalább kétszer nagyobbnak kell lennie, mint a jel legnagyobb frekvenciájú komponensének:
    $$\mathbf{f_s > 2 \cdot f_{max}}$$
    A $2 \cdot f_{max}$ frekvencia a **Nyquist-frekvencia**.
*   **Következmény:** Ha a tétel teljesül, az eredeti jel **teljes egészében rekonstruálható** a mért diszkrét adatok alapján, egy $sinc$ függvénnyel való interpolációval.

#### 82. Mutassa be az aliasing jelenségét!

Az **aliasing** (más néven frekvencia-hamisítás, lehajtás) akkor következik be, ha a mintavételi tétel megsérül, azaz $f_s \leq 2 f_{max}$.

*   **Jelenség:** A $f_{max} = f_s/2$ frekvenciánál nagyobb frekvenciájú komponensek a mintavételezés során **leképződnek** az alacsonyabb, $0$ és $f_s/2$ közötti frekvenciatartományba.
*   **Hiba:** Az $f$ és az $f + n \cdot f_s$ frekvenciájú szinuszos jelek mintavételezett értékei megegyeznek (ahol $n$ egész szám). Ez azt jelenti, hogy a magas frekvenciás komponens eltéveszti a frekvenciáját, és egy alacsonyabb frekvenciájú "hamis" jelként jelenik meg a spektrumban, meghamisítva a mért jelet.
*   **Megoldás:** A mérés előtt minden, $f_s/2$ feletti komponenst ki kell szűrni, még az analóg tartományban, anti-aliasing szűrővel.

#### 83. Mi a mintavételi (anti-aliasing) szűrő feladata és milyen követelményeknek kell megfelelnie?

1.  **Feladata:**
    Az anti-aliasing (vagy mintavételi) szűrő feladata, hogy a jelből **kiszűrje mindazt a frekvenciakomponenst**, amelynek frekvenciája nagyobb, mint a Nyquist-frekvencia ($f_s/2$). Ezt **analóg tartományban** (még az A/D átalakítás előtt) kell elvégezni, mert az aliasing csak az analóg/diszkrét konverzió után korrigálható.

2.  **Követelmények (Ideális eset):**
    Ideális esetben a szűrőnek **aluláteresztő szűrőnek** kell lennie, amely $0$-tól $f_s/2$-ig 1-es erősítéssel enged át (áteresztési sáv), és $f_s/2$ felett 0-s erősítéssel blokkol (zárási sáv).
    *   **Valós szűrők követelményei:** Mivel ideális szűrő nem létezik, valós szűrők esetén kompromisszumot kell kötni: az áteresztési sávban kis (pl. $1-\delta_1$), a zárási sávban nagy csillapításra (pl. $\delta_2$) van szükség. A valós szűrőknek átmeneti sávjuk van a sávok között.

#### 84. Mit nevezünk nulladrendű (zérusrendű) tartószervnek?

A nulladrendű tartószerv (Zero Order Hold, **ZOH**) egy elméleti modell, amelyet az A/D konverzió (mintavételezés és tartás) analóg kimenetének leírására használnak.

*   **Feladata:** A ZOH a mintavételezett értéket (az aktuális mintavételi időpillanatban vett amplitúdót) **tartja** egészen a **következő mintavételi időpillanatig**.
*   **Működése:** A kimenet egy $f(k T)$ értékű, $T$ szélességű négyszögjel.
*   **Matematikai modell:** A nulladrendű tartószerv átviteli függvénye (Laplace-tartományban):
    $$\mathbf{H_{ZOH}(s) = \frac{1 - e^{-Ts}}{s}}$$

#### 85. Mutassa be az A/D átalakítás főbb lépéseit!

Az A/D (Analóg/Digitális) átalakítás egy folyamat, amely során egy folytonos, analóg jelből (FI, folytonos értékű) diszkrét idejű és diszkrét értékű (digitális) jelet állítunk elő.

Az A/D konverzió főbb lépései (sorrendben) a valós életben:

1.  **Anti-aliasing Bemeneti Szűrés:** Először is az analóg jelet egy aluláteresztő szűrőn (anti-aliasing filter) engedjük át, hogy **kiszűrjük az $f_s/2$ feletti frekvenciákat**, ezzel megelőzve az aliasing jelenséget.
2.  **Mintavételezés és Tartás (Sampling and Hold, S&H):** Az analóg jelből $T$ időnként (mintavételi periódus) mintákat veszünk (Sampling), és ezt az értéket a következő mintavételi pontig **tartjuk** (Hold), pl. nulladrendű tartószervvel (ZOH).
    *   Ennek eredményeként a jel **diszkrét idejű** lesz.
3.  **Kvantálás (Quantization, Q):** A tartott analóg értékeket egy véges (diszkrét) értékkészlet egyik szintjéhez **rendeljük** (pl. legközelebbi egész számhoz), mivel az A/D átalakítónak véges a felbontása (bitek száma).
    *   Ennek eredményeként a jel **diszkrét értékű** (kvantált) lesz. A kvantálás hibát (kvantálási zajt) okoz.
4.  **Kódolás (Coding, C):** A kvantált diszkrét értékeket ezután egy előre meghatározott szabályrendszer szerint (pl. binárisan) **kódoljuk**.
    *   Ennek eredménye a valódi **digitális kimenet** (számsor, pl. 2-es komplemens kód).
	


#### 86. Mi az időbeli mintavételezés hatása a jel spektrumára (DTFT), és milyen esetben lesz egy jel frekvenciatartománybeli képe diszkrét?

**Az időbeli mintavételezés hatása a jel spektrumára (DTFT):**

A folytonos idejű ($x(t)$) jel mintavételezése ideális mintavételezővel, amely Dirac fésűvel ($\text{Comb}(t)$) való szorzással modellezhető,, a jel $\tilde{x}(t)$ mintavételezett változatát adja.

A mintavételezett diszkrét idejű (DI) jel Fourier-transzformáltja, a **Diszkrét Idejű Fourier Transzformáció (DTFT)** ($\tilde{X}(j\omega)$) **folytonos** függvény a frekvenciatartományban, és **periodikus** is,.

*   A DTFT periodicitása $j_s = 2\pi f_s = 2\pi/T$ periódussal jön létre, ahol $T$ a mintavételi időköz,.
*   A DTFT spektruma az eredeti folytonos jel spektrumának **ismétlődéséből** áll.
*   Ha a **Mintavételi Tétel** megsérül (azaz $f_s \leq 2 f_{max}$), akkor az ismétlődő spektrumok **átfednek**, ami az **aliasing** jelenségéhez vezet.

A DI jel DTFT-jének matematikai alakja (ha $T$ a mintavételi periódus):
$$\mathbf{\tilde{X}(j\omega) = \sum_{n=-\infty}^{\infty} x[n] e^{-j\omega nT}}$$,.

**Mikor lesz egy jel frekvenciatartománybeli képe diszkrét?**

Egy jel frekvenciatartománybeli képe (spektruma) akkor lesz **diszkrét**, ha a vizsgált jel az **időtartományban periodikus**.

*   A **Fourier-sorfejtés** egy időben folytonos, de periodikus jel spektruma diszkrét,.
*   A **Diszkrét Fourier Transzformáció (DFT)** egy időben diszkrét és **periodikusnak tekintett** jel spektrumát állítja elő, ami **diszkrét és periodikus**. A DFT-t akkor használjuk, ha egy N pontból álló, **véges hosszúságú** adatsort periodikusnak tekintünk, ami a gyakorlati számítások alapja,.

#### 87. Definiálja a Diszkrét Fourier Transzformációt (DFT)!

A **Diszkrét Fourier Transzformáció (DFT)** egy gyakorlati matematikai eszköz, amelyet **véges hosszúságú**, diszkrét idejű adatsorok ($N$ pont) frekvenciaelemzésére használnak. A DFT a folytonos frekvenciatartomány diszkrét frekvenciapontokon vett mintavételezését jelenti.

**Definíció:** Egy $N$ pontból álló $x[n]$ diszkrét idejű jel DFT-je ($X[k]$) a következő összefüggéssel adható meg, ahol $n$ az időindex, $k$ a frekvenciaindex:

$$\mathbf{X[k] = \sum_{n=0}^{N-1} x[n] e^{-j\frac{2\pi}{N} kn}}, \quad \mathbf{k = 0, 1, 2, \ldots, N-1}$$.

A hozzá tartozó inverz transzformáció (IDFT), amely az idősort állítja vissza a spektrumból:

$$\mathbf{x[n] = \frac{1}{N} \sum_{k=0}^{N-1} X[k] e^{j\frac{2\pi}{N} kn}}, \quad \mathbf{n = 0, 1, 2, \ldots, N-1}$$.

#### 88. Értelmezze a DFT kimenetét – hány pontból áll, milyen frekvenciaértékekhez tartoznak ezek, hogyan számíthatunk belőle amplitúdó és fázisspektrumokat?

**A DFT kimenetének értelmezése:**

1.  **Pontok száma:**
    A DFT kimenete ($X[k]$) szintén egy **$N$ pontból álló számsor**, ahol $N$ a bemeneti diszkrét jel (idősor) hossza. $k$ indexe $0$-tól $N-1$-ig fut.

2.  **Frekvenciaértékek (Freki-tengely):**
    A $k$ indexek diszkrét frekvenciaértékeket képviselnek. Az egyes $k$ indexekhez tartozó frekvencia $f_k$ a frekvenciafelbontás ($\Delta f$) segítségével adható meg:
    $$\mathbf{f_k = k \cdot \Delta f = \frac{k}{T_m} = \frac{k}{N \cdot T}},$$
    ahol $T_m$ a teljes mérési idő ($T_m = N \cdot T$),.

    A frekvenciaindexek jelentése (kétoldalas spektrum ábrázolásakor):
    *   $k=0$: **DC komponens** (a jel átlagos értéke).
    *   $k=1, 2, \ldots, N/2 - 1$: **Pozitív frekvenciák** (alap- és felharmonikusok).
    *   $k=N/2$: **Nyquist-frekvencia** ($f_{Nyquist} = f_s/2$) (páros $N$ esetén).
    *   $k=N/2 + 1, \ldots, N - 1$: **Negatív frekvenciák** (a $X[k]$ konjugáltjai).

3.  **Amplitúdó- és fázisspektrum számítása:**
    A DFT kimenete ($X[k]$) **komplex számokat** tartalmaz. A spektrum valós értékű összetevői (amplitúdó és fázis) ebből a komplex számból számíthatók:

    *   **Amplitúdóspektrum:** A normalizált DFT abszolút értékét kell venni, ami a jel amplitúdójának felét adja: $\mathbf{|X'[k]| = |X[k]|/N}$.
    *   **Fázisspektrum:** A komplex DFT argumentumát/fázisát kell venni, amely megegyezik a vizsgált jel kezdeti fázisával: $\mathbf{\phi_k = \angle X[k]}$.

#### 89. Mi határozza meg a frekvenciafelbontás értékét a DFT esetén?

A **frekvenciafelbontás** ($\Delta f$) azt határozza meg, hogy a spektrum két szomszédos frekvenciapontja közötti távolság mekkora. Ez az érték kulcsfontosságú annak meghatározásában, hogy a DFT képes-e elkülöníteni két közeli frekvenciakomponenst.

A frekvenciafelbontás értéke a DFT esetén kizárólag a **teljes mérési időtől ($T_m$)** függ, és **független a mintavételi frekvenciától ($f_s$)**,:

$$\mathbf{\Delta f = \frac{1}{T_m}}$$.

Mivel a mérési idő $T_m$ a minták számával ($N$) és a mintavételi periódussal ($T$) adható meg ($T_m = N \cdot T = N/f_s$), a frekvenciafelbontás fordítottan arányos a minták számával: $\mathbf{\Delta f = f_s / N}$ (bár a forrás szerint az $f_s$től független, de a képletből az látszik, hogy $N$ pont esetén $f_s$ és $N$ arányától függ, mivel $T_m = N/f_s$). A forrás azonban hangsúlyozza, hogy $\mathbf{\Delta f = 1/T_m}$.

Minél **hosszabb a mérési idő ($T_m$)**, annál **kisebb a frekvenciafelbontás** (azaz annál sűrűbbek a frekvenciapontok), ami jobb felbontást eredményez a spektrumban.

#### 90. Mi a Gyors Fourier Transzformáció (FFT) számításigénye, min alapszik az algoritmus és mik az alkalmazhatóságának korlátai?

A **Gyors Fourier Transzformáció (FFT)** egy rendkívül gyors algoritmus a Diszkrét Fourier Transzformáció (DFT) kiszámítására,.

1.  **Számításigény (Komplexitás):**
    *   A DFT közvetlen számítása $N$ pontra $O(N^2)$ műveletet igényel.
    *   A Fast Fourier Transform (FFT) segítségével a szükséges műveleti igény $\mathbf{O(N \cdot \log_2(N))}$. Ez a különbség **extrém nagy $N$ értékek** esetén drámai időmegtakarítást jelent.

2.  **Az algoritmus alapja:**
    Az FFT algoritmus a **Danielson-Lánczos lemmán** alapszik, amely kihasználja a DFT számításában rejlő szimmetriát és periodicitást,.
    *   Az alapötlet, hogy egy **$N$ pontból álló DFT** számítását fel lehet bontani **két $N/2$ pontból álló DFT** összegére,,.
    *   Ezt a felosztást rekurzívan addig folytatják, amíg 2 pontos DFT-k maradnak, amelyek számítása elhanyagolható (összeadás/kivonás),.

3.  **Alkalmazhatóságának korlátai:**
    *   **Pontszám (N):** Az FFT algoritmus csak akkor használható (vagy sokkal hatékonyabb), ha a minták száma ($N$) a **kettő hatványa** ($N=2^k$),.
    *   **Zero Padding:** Ha a mérési adatsor hossza nem kettő hatványa, **nullákkal kell kiegészíteni** ("Zero padding") a legközelebbi $2^k$ értékre. A nullákkal kiegészítés az időtartományban négyszögjellel való szorzást jelent, ami a frekvenciatartományban $\text{sinc}(t)$ függvénnyel való konvolúciót eredményez, ami **torzíthatja a végeredményt**.
    *   **Komponensek száma:** Ha csak nagyon kevés spektrális komponensre van szükség, a DFT is elegendő lehet, és nincs értelme a zero padding okozta torzításnak,.

#### 91. Adja meg egy SISO LTI DI rendszer kimenet-bemenet viszonyát leíró differenciaegyenlet általános alakját!

Egy diszkrét idejű (DI) Single-Input Single-Output (SISO) Lineáris Időinvariáns (LTI) rendszer **differenciaegyenlete** írja le a kimeneti jel ($y[n]$) és a bemeneti jel ($u[n]$) közötti kapcsolatot.

Az általános differenciaegyenlet a következő (feltételezve, hogy $a_0 \neq 0$):

$$\mathbf{\sum_{k=0}^{N} a_k y[n - k] = \sum_{k=0}^{M} b_k u[n - k]}$$.

*   $N$ a differenciaegyenlet rendje (ami a rendszer pólusainak/tárolóinak számát jelenti).
*   $M$ a bemeneti (gerjesztő) jel időbeli előzményeinek számát jelöli (valós fizikai rendszerek esetén $M \leq N$).
*   $a_k$ (kimeneti) és $b_k$ (bemeneti) az együtthatók, amelyek a rendszerállandók.

Az egyenlet rekurzív módon is kifejezhető, ha $y[n]$ aktuális kimenetet fejezzük ki a múltbeli kimenetek és a bemeneti értékek függvényében:

$$\mathbf{y[n] = \frac{1}{a_0} \left( \sum_{k=0}^{M} b_k u[n - k] - \sum_{k=1}^{N} a_k y[n - k] \right)}$$,.

#### 92. Fejezze ki egy DI SISO LTI rendszer $y[n]$ aktuális kimenetét rekurzív módon és ábrázolja a rendszert Direkt II formában!

**Az $y[n]$ aktuális kimenet rekurzív kifejezése:**

A 91. pontban megadott differenciaegyenlet rekurzív alakja:
$$\mathbf{y[n] = \frac{1}{a_0} \left( \sum_{k=0}^{M} b_k u[n - k] - \sum_{k=1}^{N} a_k y[n - k] \right)}$$,.

Ez a formula azt mutatja, hogy az aktuális kimenet ($y[n]$) függ:
1.  Az **aktuális és múltbeli bemeneti értékektől** ($u[n-k]$, $k=0 \dots M$).
2.  A **múltbeli kimeneti értékektől** ($y[n-k]$, $k=1 \dots N$), ami a **visszacsatolás** (rekurzió) miatt van,.

**Direkt II forma ábrázolása:**

A Direkt II forma egy kanonikus (minimalista) struktúra a DI rendszerek (szűrők) ábrázolására, amely minimalizálja a késleltető elemek ($z^{-1}$ vagy $D$ jelek) számát.

A Direkt II forma abból adódik, hogy az átviteli függvény két sorosan kapcsolt részre bontható, és a belső késleltető elemek ($z^{-1}$) közösek a két részben,:

1.  **Számláló rész (nem rekurzív)**: A bemeneti oldalon lévő előrecsatolás (FIR rész).
2.  **Nevező rész (rekurzív)**: A kimeneti oldalon lévő visszacsatolás (IIR rész).

A Direkt II forma ábrázolásakor először a bemeneti jelet konvoláljuk a nem rekurzív résszel, létrehozva egy **köztes állapotot** ($w[n]$), majd a rekurzív visszacsatolást ezen a köztes állapoton keresztül hajtjuk végre, minimalizálva a késleltető elemek számát $N$-re,.

*   (Ábrázolás: Az ábrázolás magát a diagramot nem tudom reprodukálni, de a lényeg, hogy a késleltető elemek $z^{-1}$ vagy $D$)– vannak az **előre- és a visszacsatolási útvonalon** egy helyen.

#### 93. Ábrázoljon egy egytárolós DI rendszert Direkt I és Direkt II formában!

Egy egytárolós (elsőrendű, $N=1$) rendszer, ha $M=1$ is, a következő differenciaegyenlettel írható le (ahol $a_0=1$ a normáltság kedvéért, és $-a$ a visszacsatolási együttható),:
$$y[n] = -a_1 y[n-1] + b_0 u[n] + b_1 u[n-1]$$
(A források egy példáján alapulva, ahol $-a$ volt az $a_1$ együttható).

**1. Direkt I forma:**
A Direkt I forma a differenciaegyenletet követi közvetlenül, két külön ággal: az egyik a bemenet késleltetéseit és súlyozását (FIR rész), a másik a kimenet késleltetéseit és súlyozását (IIR rész) tartalmazza,.
*   Az ábrázolásban megjelenik a bemenet késleltetője ($D$ vagy $z^{-1}$) $u[n]$ és $u[n-1]$ számára, majd az összegzés. A kimenet is késleltetve van $y[n-1]$ számára, majd az is összegződik.
*   **Erőforrásigényesebb**, mivel kétszer annyi késleltető elemre van szükség, mint a rendszám ($2N$ vagy $N+M$).

**2. Direkt II forma:**
A Direkt II forma abból adódik, hogy a rekurzív és a nem rekurzív részek felcserélhetők (LTI rendszerek soros kapcsolásának kommutativitása miatt).
*   A Direkt II forma a **minimális számú késleltető elemet** használja (itt 1 darab $D$ vagy $z^{-1}$ az elsőrendű rendszerhez).
*   A késleltető elem egy **közös változót** ($w[n-1]$) tárol, amelyből a visszacsatolt rész ($a_1 w[n-1]$) és az előrecsatolt rész ($b_0 w[n] + b_1 w[n-1]$) is számítható.

#### 94. Mit nevezünk FIR szűrőnek és miért szokták konvolúciós szűrőnek is hívni? Írja $y[n]$ aktuális kimenetét rekurzív módon!

**FIR Szűrő (Finite Impulse Response):**

A FIR (Véges Impulzusválaszú) szűrők olyan digitális szűrők, amelyek differenciaegyenletében **nincs visszacsatolás** (rekurzió), azaz a kimenet **nem függ a múltbeli kimeneti értékektől**.

*   **Jellemzője:** Az általános differenciaegyenletben minden $a_k$ együttható nulla ($a_k=0$ minden $k \geq 1$-re), és $a_0 = 1$ (normálva).
*   **Impulzusválasz:** A szűrő súlyfüggvénye ($g[n]$) csak **véges számú nem nulla értéket** tartalmaz (véges impulzusválasz),.
*   **Stabilitás:** A FIR szűrő **mindig stabil**, mivel nincs rekurzív tagja.

**Miért nevezik konvolúciós szűrőnek?**

A FIR szűrőket konvolúciós szűrőknek is nevezik, mert a szűrő kimenete $y[n]$ **közvetlenül a bemeneti jel ($u[n]$) és a szűrő impulzusválaszának ($g[n]$) diszkrét konvolúciójaként** írható fel,.

*   A szűrő együtthatói ($b_k$) éppen a diszkrét impulzusválasz elemei ($g[k]$).
*   A mozgóátlag egy egyszerű FIR szűrő, amely konvolúció egy négyszögablakkal.

**$y[n]$ aktuális kimenetének rekurzív alakja (valójában nem rekurzív):**

A FIR szűrő aktuális kimenete ($y[n]$) a bemenet súlyozott, késleltetett értékeinek összegeként adható meg:
$$\mathbf{y[n] = \sum_{k=0}^{M} b_k u[n - k]}$$.

Vagy, ha $g[k]$ az impulzusválasz, $M$ hosszúságú (az $M+1$ együtthatóhoz):
$$\mathbf{y[n] = \sum_{k=0}^{M} g[k] u[n - k]}$$.

#### 95. Mit nevezünk IIR szűrőknek? Írja $y[n]$ aktuális kimenetét rekurzív módon!

**IIR Szűrő (Infinite Impulse Response):**

Az IIR (Végtelen Impulzusválaszú) szűrők olyan digitális szűrők, amelyek differenciaegyenletében **van visszacsatolás** (rekurzió),.

*   **Jellemzője:** A kimenet nemcsak a bemenet pillanatnyi és múltbeli értékeitől függ, hanem a **múltbeli kimeneti értékektől** is, azaz $a_k \neq 0$ legalább egy $k \geq 1$ indexre,.
*   **Impulzusválasz:** A visszacsatolás miatt a szűrő impulzusválasza ($g[n]$) ideális esetben **végtelen ideig tart** (végtelen impulzusválasz), bár az exponenciális burkoló miatt a gyakorlatban lecseng.
*   **Előnyök/Hátrányok:** Az IIR szűrők kevesebb tagot igényelnek a realizáláshoz, mint egy azonos karakterisztikájú FIR szűrő (kisebb $M$ és $N$). Hátránya, hogy a rekurzió miatt **instabilitási problémák** léphetnek fel, és a tervezés pontosságot igényel.

**$y[n]$ aktuális kimenetének rekurzív alakja:**

Az IIR szűrő aktuális kimenetét az általános differenciaegyenlet rekurzív alakja adja meg:

$$\mathbf{y[n] = \frac{1}{a_0} \left( \sum_{k=0}^{M} b_k u[n - k] - \sum_{k=1}^{N} a_k y[n - k] \right)}$$,.

Ez a kifejezés világosan mutatja a **rekurziót** a második szumma tagban, amely a múltbeli kimeneti értékek ($y[n-k]$) súlyozott összegét tartalmazza.

---
*Összehasonlításként, a FIR szűrők (94. pont) csak az aktuális és múltbeli bemeneti mintákra támaszkodnak, míg az IIR szűrők (95. pont) visszacsatolást is alkalmaznak.*
