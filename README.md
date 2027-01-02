# Ensin ja sitten | First and Then

[Suomeksi](#suomeksi) · [English](#english)

## Suomeksi

Ensin–sitten-taulu lapsille, jotka harjoittelevat toimintojen järjestystä kuvien avulla. Toimii selaimessa tabletilla, puhelimella ja tietokoneella.

### Oppilaan sivu

1. Ensimmäinen ruutu on vihreä. Lapsi vetää siihen kuvan sormella tai napauttaa kuvaa.
2. Kun kuva on oikea, nuoli alkaa liikkua ja toinen ruutu muuttuu vihreäksi.
3. Jos kuva ei ole oikea, se palaa rauhallisesti paikalleen. Kahden yrityksen jälkeen oikea kuva saa vihreän reunan.
4. Kun molemmat ruudut ovat täynnä, painetaan **Seuraava**.

### Opettajan sivu

- Järjestä, poista ja lisää toimintoja. Oppilaan vastaus tarkistetaan tätä järjestystä vasten.
- Valitse kielet: suomi, englanti tai molemmat.
- Valitse, montako kuvaa lapsi näkee kerralla (2–8).
- Valitse, kuuluuko oikeasta kuvasta sävelmä ja näkyykö ilotulitus. Molemmat ovat oletuksena pois.
- Kaksi valmista aihetta: kouluruokailu (15 vaihetta) ja koulupäivä (10 vaihetta).

### Käyttöönotto

Valitse **Code → Download ZIP**, pura tiedosto ja avaa `index.html` selaimessa. Pidä `img`-kansio samassa paikassa. Mitään ei tarvitse asentaa.

### Suunnitteluratkaisut

- **Vihreä väri ohjaa.** Vain yksi ruutu on kerrallaan vihreä, joten lapsi näkee, mihin kuva kuuluu.
- **Opettaja päättää järjestyksen.** Ruokalan reitti voi olla eri kouluissa erilainen.
- **Ei sanaa ”väärin”.** Palaute on ”Kokeile toista kuvaa”.
- **Ääni ja ilotulitus ovat valinnaisia.** Ne ovat oletuksena pois. ♪-painike kytkee äänen.
- **Vetäminen ei ole pakollista.** Kuvan voi valita myös napauttamalla tai näppäimistöllä. Liikkuvat osat pysähtyvät, jos laitteessa on käytössä liikkeen vähennys.

### Saavutettavuus: mitä muuttui tammikuussa 2027 ja miksi

WCAG 2.2 on kansainvälinen verkkosaavutettavuuden ohjeisto. Kohdassa 2.5.7 (taso AA) vaaditaan, että kaiken, minkä voi tehdä vetämällä, voi tehdä myös ilman vetämistä. **Tämä sivu täytti sen jo:** kuvan voi napauttaa. Tarkistuksessa löytyi kuitenkin muita puutteita, ja ne korjattiin.

| WCAG 2.2 | Ennen | Nyt | Miksi tämä auttaa lasta |
| --- | --- | --- | --- |
| [1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum) (AA) | Valkoinen teksti vihreällä 3,47:1 | Tummempi vihreä, 5,38:1 (raja 4,5:1) | Painikkeen teksti erottuu |
| [1.4.11](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast) (AA) | Tyhjän ruudun reuna 2,11:1 | 4,08:1 (raja 3:1) | Lapsi näkee, missä ruutu on |
| [2.2.2](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide) (A) | Vihreä ruutu ja nuoli liikkuivat koko ajan | Liike loppuu alle 5 sekunnissa | Liike ei vie huomiota kuvista |
| [2.4.3](https://www.w3.org/WAI/WCAG22/Understanding/focus-order) (A) | Näppäimistön kohdistus katosi valinnan jälkeen | Kohdistus siirtyy seuraavaan kuvaan | Sivua voi käyttää näppäimistöllä tai kytkimellä |
| [2.5.7](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements) (AA) | Napautus toimi | Ei muutosta | Vetäminen on monelle lapselle vaikeaa |

Nämä muutokset **eivät ole WCAG-vaatimuksia**, vaan omia suunnitteluvalintoja:

| Oma valinta | Miksi |
| --- | --- |
| Ääni ja ilotulitus ovat oletuksena pois. Opettaja kytkee ne päälle. | Osa lapsista kuormittuu äänistä ja liikkeestä. Aikuinen tuntee lapsen ja päättää. |
| Väärästä kuvasta ei kuulu ääntä eikä kuva tärise. | Kokeileminen ei saa tuntua rangaistukselta. Sivu sanoo ”Kokeile toista kuvaa”. |

**Mitä tämä ei todista.** Automaattinen tarkistus (axe-core, WCAG 2.2 A ja AA) ei löytänyt virheitä testatuissa näkymissä 2.1.2027. Automaattinen tarkistus löytää vain osan ongelmista. Ruudunlukijalla tai oppilaiden kanssa ei ole vielä testattu, eikä virallista WCAG-arviointia ole tehty.

### Rajaukset

- Tämä on luokan kuvatuki, ei kuntoutusmenetelmä. Vaikutuksia ei ole tutkittu, eikä niistä luvata mitään.
- Järjestys ja asetukset tallentuvat vain käytettävän laitteen selaimeen.
- Sivu ei kysy eikä tallenna oppilaiden nimiä tai muita henkilötietoja. Fontti haetaan Google Fonts -palvelusta.

---

## English

A first–then board for children who practise the order of everyday actions with pictures. It runs in a browser on a tablet, phone or computer.

### Pupil page

1. The first frame is green. The child drags a picture into it, or taps the picture.
2. After a right choice an arrow starts to flow, and the second frame turns green.
3. A picture that doesn't fit slides calmly back. After two tries the right picture gets a green edge.
4. When both frames are full, press **Next**.

### Teacher page

- Reorder, remove and add actions. The pupil's choice is checked against this order.
- Choose the languages: Finnish, English or both.
- Choose how many pictures the child sees at a time (2–8).
- Choose whether a right picture plays a tune and shows fireworks. Both are off by default.
- Two ready-made topics: school lunch (15 steps) and school day (10 steps).

### How to use

Choose **Code → Download ZIP**, unzip the file and open `index.html` in a browser. Keep the `img` folder next to it. Nothing to install, no dependencies, no build step.

### Design decisions

- **Green leads the way.** Only one frame is green at a time, so the child can see where the picture goes.
- **The teacher sets the order.** The route through the lunch line differs from school to school.
- **Never the word "wrong".** The feedback is "Try another picture".
- **Sound and fireworks are optional.** They are off by default. The ♪ button turns the sound on.
- **Dragging is not required.** Tapping and the keyboard work too. Motion stops when the device asks for reduced motion.

### Accessibility: what changed in January 2027 and why

WCAG 2.2 is the international standard for web accessibility. Criterion 2.5.7 (level AA) says that anything done by dragging must also be possible without dragging. **This page already met it:** a picture can be tapped. The check found other gaps, and those were fixed.

| WCAG 2.2 | Before | Now | Why it helps the child |
| --- | --- | --- | --- |
| [1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum) (AA) | White text on green, 3.47:1 | Darker green, 5.38:1 (minimum 4.5:1) | The button text stands out |
| [1.4.11](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast) (AA) | Edge of an empty frame, 2.11:1 | 4.08:1 (minimum 3:1) | The child can see where the frame is |
| [2.2.2](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide) (A) | The green frame and arrow never stopped moving | Motion ends in under 5 seconds | Motion does not pull attention from the pictures |
| [2.4.3](https://www.w3.org/WAI/WCAG22/Understanding/focus-order) (A) | Keyboard focus was lost after a choice | Focus moves to the next picture | The page works with a keyboard or a switch |
| [2.5.7](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements) (AA) | Tapping worked | No change | Dragging is hard for many children |

These changes are **not WCAG requirements**. They are design choices:

| Own choice | Why |
| --- | --- |
| Sound and fireworks are off by default. The teacher turns them on. | Sound and motion are too much for some children. The adult knows the child and decides. |
| A picture that does not fit makes no sound and does not shake. | Trying should not feel like a punishment. The page says "Try another picture". |

**What this does not prove.** An automated check (axe-core, WCAG 2.2 A and AA) found no violations in the views tested on 2 January 2027. Automated checks find only some problems. The pages have not yet been tested with a screen reader or with pupils, and no formal WCAG audit has been done.

### Limits

- This is a classroom visual support, not an intervention. It has not been evaluated, and no claims are made about its effects.
- The order and settings are saved only in the browser of the device in use.
- The page does not ask for or store pupils' names or other personal data. The font loads from Google Fonts.

---

**Kuvat / Images:** Yang Xu-Hakala, tekoälyavustaja Clauden avulla / drawn with the AI assistant Claude. Maksuton ei-kaupalliseen opetuskäyttöön. / Free for non-commercial educational use.

**Tekijä / Author:** Yang Xu-Hakala, Helsinki
