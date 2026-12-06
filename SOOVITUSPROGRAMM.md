# PRIV.DRIV. sõbrasoovituse boonuskrediidi mudel

## Kinnitatud jaotus

Boonus arvestatakse soovitatud kliendi teenuse tegelikult tasutud summalt ning tekib alles pärast teenuse lõpetamise kinnitamist.

| Soovitusahela tasand | Boonus |
|---|---:|
| 1. tasand | 3% |
| 2. tasand | 2% |
| 3. tasand | 1,5% |
| 4. tasand | 1% |
| 5. tasand | 0,5% |
| **Kokku** | **8%** |

## Reeglid

- Arvestuse aluseks on teenuse tegelikult tasutud summa.
- Boonus tekib ainult pärast makse kinnitamist ja sõidu või kullerteenuse lõpetatuks märkimist.
- Tühistatud, tagastatud või lõpetamata teenus boonust ei tekita. Tagastuse korral tuleb vastav boonuskorrektsioon teha.
- Süsteem liigub kliendi soovitaja seosest ülespoole kuni viie tasandini.
- Puuduva tasandi protsenti ei jaotata automaatselt teistele tasanditele.
- Boonus kantakse soovitaja PRIV.DRIV. krediidikontole eraldi tehinguna koos lähte tellimuse, kliendi, tasandi, määra ja summaga.
- Iga tellimuse ja tasandi kohta tohib boonust krediteerida ainult üks kord.
- Administraator näeb boonuste arvestust, parandusi ja seoseahelat.

## Näide

100 euro suuruse lõpetatud ja tasutud teenuse korral on tasandite boonused vastavalt 3,00 €, 2,00 €, 1,50 €, 1,00 € ja 0,50 €. Maksimaalne kogusumma on 8,00 €.

## Tehniline rakendus

Mudel tuleb rakendada serveripoolselt Supabase'is. Kliendibrauser ei tohi ise boonussummasid arvutada ega krediidikontot muuta. Arvestus käivitatakse usaldusväärse makse- ja teenuse lõpetamise kinnituse järel idempotentse andmebaasifunktsiooni või Edge Functioni kaudu.

## Esimene soovituskood

`SOHVER-START` on algne soovituskood. Iga registreeritud soovitaja saab hiljem oma isikliku koodi ja lingi.
