Jsme velmi rádi, že jste se rozhodli dozvědět více o bezplatném pluginu, který je vyvíjen a spravován přímo Zásilkovnou. Určitě byste rádi zjistili, jaké funkce Vám náš plugin nabízí. V následujícím textu naleznete kapitoly, které obsahují nejen přehled funkcí, ale také návod, jak plugin nastavit a používat. Pusťme se tedy do toho.

# Funkce

### Instalace našeho pluginu Vám umožní:

* Doručení na výdejní místa Zásilkovny (Česká republika, Slovensko, Maďarsko a Rumunsko).
* Doručení na výdejní místa dopravců v celé Evropě.
* Automatické odesílání objednávek do Zásilkovny na jedno kliknutí.
* U každé objednávky se po odeslání do Zásilkovny automaticky zobrazí číslo zásilky s proklikem na webovou stránku s trasováním zásilky.
* Tisk štítků, včetně štítků dopravců.
* Ověření věku 18+ můžete nastavit pro každý produkt. Při výdeji zásilky na výdejním místě bude ověřen věk zákazníka. 
* Tisk seznamu zásilek.
* Možnost změnit výdejní místo při úpravě objednávky.

### Vaši zákazníci uvidí ve Vašem obchodě dvě změny:

* Výběr výdejního místa v pokladně eshopu pomocí widgetu v6.
* Widget HD - nástroj, pomocí kterého mohou zákazníci před dokončením objednávky ověřit adresu doručení. Můžete si vybrat, zda má být ověření povinné, nepovinné nebo se nemá používat vůbec

# Instalace pluginu

Připravili jsme pro Vás stručný návod, ve kterém Vám ukážeme základní nastavení, která je třeba provést, než začnete pracovat s pluginem Zásilkovna. 

Pokud zatím nemáte nainstalovanou starší verzi pluginu, přejděte do správy svého obchodu. Plugin nainstalujte v sekci **pluginy**.  

Klikněte tedy na **Pluginy** a v následující nabídce vyberte **Instalace pluginů**. Na kartě **instalace pluginů** zadejte do vyhledávacího pole vpravo Packeta. Najděte plugin **Packeta** a klikněte na **Instalovat** a pak na **Aktivovat**. 

![screen3](https://user-images.githubusercontent.com/57401091/161015593-56234b89-c481-430b-85ff-9eb8c63c6bbb.png)

![0 2 aktivovat](https://user-images.githubusercontent.com/57401091/160993815-2c2963c0-8867-4b2a-8428-fbe91eba7179.png)

Po úspěšné instalaci pluginu se v seznamu záložek Woocommerce administrace objeví i záložka Zásilkovna, která obsahuje možnosti nastavení pluginu.

# Nastavení

Chcete-li začít plugin používat, musíte projít tímto nastavením:  
1. Nastavení dopravních zón ve WooCommerce
2. Nastavení sekce Produkty
3. Obecné nastavení pluginu Packeta
4. Provést aktualizaci a nastavení dopravců

## Nastavení dopravních zón ve WooCommerce

Nastavení našeho pluginu vyžaduje nastavení zón dopravy v sekci **WooCommerce**. Pro prvotní nastavení našeho pluginu je důležitá záložka **doprava** a kategorie **Zóny dopravy**.

* Tato záložka obsahuje výčet veškerých zón dopravy, ke kterým lze následně přiřadit přepravní metody, které v dané zóně mají být nabízeny. 
* Chcete-li v dané zóně dopravy použít dopravu Zásilkovna, je třeba tento způsob dopravy aktivovat.

Vyberte zónu dopravy a klikněte na **Upravit** pod ní.

![2 doprava zony](https://user-images.githubusercontent.com/57401091/160996614-0dfed70a-3c84-4b98-80e6-90bf4cfd7098.png)


Klikněte na **Přidat způsob dopravy**, zvolte **Packeta** a klikňete na **Přidat způsob dopravy**.  

V části **Způsoby dopravy** by tato metoda měla být automaticky povolena. Nastavení se automaticky uloží. 

Pokud povolena není, klikněte na **Povoleno** u dopravy **Packeta**. Je potřeba nastavení uložit kliknutím na **Uložit změny**.

![3 metoda prepravy](https://user-images.githubusercontent.com/57401091/160998476-892899fa-8432-4a70-893f-9ac8f0912b39.png)

Takto postupujte pro všechny zóny dopravy, pro které chcete povolit metodu dopravy Packeta.

## Nastavení sekce Produkty

Náš plugin Vám přidává možnost zaškrtnout u produktu v záložce **Zásilkovna** funkci **Ověření věku 18+**. V případě zásilky, která by obsahovala produkt s tímto parametrem zaškrtnutým, bude při předání zásilky příjemci vyžadováno ověření věku. Tuto funkci naleznete v sekci  **Produkty**, v podsekci **Přehled produktů**. Při vybraném produktu klikněte na tlačítko **upravit**. V následující kartě naleznete **Data o produktu**, kde je kategorie **Zásilkovna**. V té naleznete zmíněnou funkci **Ověření věku 18+**. 

![4 overeni veku](https://user-images.githubusercontent.com/57401091/161009075-fc763c7b-44df-4738-85f7-7c891a891b43.png)

Plugin dokáže také spočítat celkovou hmotnost zásilky, pokud mají produkty v záložce Doprava vyplněnou hmotnost.  

**Pokud nemáte nastavenou hmotnost pro každý produkt, doporučujeme tuto položku nastavit.** 

V případě, že produkty v košíku nebudou mít nastavenou hmotnost, bude potřeba zadat hmotnost zásilky ručně v administraci zásilky. Více informací k administraci zásilky naleznete v sekci **Práce s pluginem**.

![5 doprava - hmotnost](https://user-images.githubusercontent.com/57401091/161010311-f0c16741-623c-457e-b8ad-23dd83682559.png)

## Obecné nastavení pluginu Packeta

Nyní je třeba nakonfigurovat základní nastavení pluginu v sekci **Zásilkovna**, kategorie **nastavení**. 

![6 zasilkovna nastaveni](https://user-images.githubusercontent.com/57401091/161011184-fa1cf9d6-6219-41fc-bfbd-f911d6fca8e5.png)

### API heslo 

Zde se vyplňuje API heslo Vašeho klientského účtu v Zásilkovně. Toto heslo lze nalézt v sekci [Klientská podpora](https://client.packeta.com/support/).

![7 API](https://user-images.githubusercontent.com/57401091/161012606-784c36ec-e8ea-4cd3-a8d4-034155f21141.png)

### Odesílatel 

Tento parametr vyžaduje konkrétního **Odesílatele** vytvořeného ve Vaší **klientské sekci**, který se bude využívat pro podání zásilky do našeho systému. Do tohoto pole se vyplňuje **označení** daného odesílatele, které lze nalézt v **klientské sekci**, v podsekci **Informace o uživateli** v poli [Odesílatelé](https://client.packeta.com/senders/). 

![8 Oznaüen°](https://user-images.githubusercontent.com/57401091/161013512-53e4c94f-dcb9-4771-9cbb-71a2614653c2.png)

### Formát štítku Zásilkovny 

Nyní je třeba zvolit formát štítku pro zásilky na výdejní místa pro případ nemožnosti generování přímých štítků dopravce.  

POZNÁMKA: Formáty štítku označené 1ks/stránka slouží ke generování jednotlivých štítků pro tisk skrze štítkovačky. 

### Formát štítku dopravce 

Zde je třeba zvolit formát štítku pro případ, kdy bude k dispozici generování přímých štítků dopravců. 

### Platební metoda, která reprezentuje dobírku 

Zvolte Vaši platební metodu, která je považována za dobírku. Objednávka s touto platební metodou bude mít uvedenou dobírku ve výši celkové ceny objednávky.  

Možnost "--" slouží k vypnutí možnosti zasílání na dobírku skrze Zásilkovnu. Při výběru této možnosti se žádná objednávka do Zásilkovny nepropíše s dobírkou.  

### Hmotnost balení 

Tento parametr slouží k uvedení průměrné hmotnosti obalového materiálu fyzické zásilky. Tato hmotnost se přičítá k hmotnosti zboží při automatickém výpočtu hmotnosti zásilky. Ale pouze v případě, že alespoň jeden produkt v zásilce má nastavenou hmotnost. 

**Klikněte na tlačítko uložit změny. ** 

## Provést aktualizaci dopravců 

Než přejdeme k nastavení jednotlivých dopravců, je třeba je aktualizovat. V sekci **Zásilkovna - Nastavení dopravců** klikněte na tlačítko **Provést aktualizaci dopravců**. Po aktualizaci se seznam níže zaplní všemi dostupnými zeměmi, kam lze se Zásilkovnou doručovat.  

**POZNÁMKA**: V seznamu zemí jsou uvedeny i země, které vyžadují celní deklarace, s dopravci těchto zemí náš plugin v tuto chvíli nedokáže pracovat a dopravci těchto zemí nejdou nastavit ani povolit. Zobrazuje se u nich hláška s modrým pruhem "Tohoto dopravce nelze použít, protože vyžaduje zadání celní deklarace"  

![9 Aktualizace](https://user-images.githubusercontent.com/57401091/161017381-7f39e97b-d82a-463e-9b3e-e2e460991488.png)

## Nastavení dopravců 

Nyní je třeba pro každou zemi nastavit dopravu, kterou chcete použít. Sekce **Zásilkovna - Země** obsahuje seznam zemí, ve kterých je možné doručovat za pomoci Zásilkovny. Vlevo od země, kterou chcete nastavit, klikněte na **Nastavit**. 

![10 Dopravci](https://user-images.githubusercontent.com/57401091/161018142-b689e579-1e2b-4aa5-a2e7-4719614b9049.png)

**POZOR!** Dopravce nastavujte postupně. Nejprve je třeba zaškrtnout pole **Aktivní dopravce** pokud dopravce chcete používat. Po nastavení dopravce nezapomeňte kliknout na **Uložit změny**. Jinak hrozí smazání vyplněných údajů. Nezapomeňte takto nastavovat dopravce po jednom a postupně nastavení každého dopravce ukládat.  

### Aktivní dopravce  

Toto pole zaškrtněte pokud chcete dopravce aktivovat. 

### Zobrazovaný název  

Zde vyplňte název, pod jakým se bude daný dopravce zobrazovat ve Vašem eshopu při výběru dopravy. Povinné! 

### Váhová pravidla  

Váhová pravidla určují cenu dopravy pro zásilky s hmotností do uvedené hodnoty. Každý aktivní dopravce musí mít alespoň jedno validní váhové pravidlo, aby šel uložit. Lze je přidávat tlačítkem **Přidat další váhové pravidlo**. Pravidel přirážky k dobírce může být nastaveno libovolně mnoho. Je však nutné mít nastavenou alespoň jednu sadu pravidel. Povinné! 

### Výchozí přirážka k dobírce  

Tento parametr určuje přirážku v případě zvolení dobírky. 

### Pravidla přirážky k dobírce  

Tato pravidla určují výši přirážky k dobírce v závislosti na ceně zásilky. Pravidel přirážky k dobírce může být nastaveno libovolně mnoho. 

### Limit pro dopravu zdarma  

Toto pole slouží k nastavení limitu, po jehož překročení bude daná doprava nabízena zdarma.  

### Ověření adresy 

Pokud nastavujete dopravu na adresu, máte možnost nastavit ověření doručovací adresy. Tato adresa bude ověřena v košíku. Je možné nastavit povinné ověření, volitelné ověření nebo ověření nepoužívat vůbec. Rozhodnete-li se pro používání ověření adresy, v pokladně se při výběru dopravce, zobrazí tlačítko **Ověřit doručovací adresu**. 

![11 misto vyzvednuti](https://user-images.githubusercontent.com/57401091/161021012-98239fda-035a-4757-8283-6bc9b2495228.png)

Po kliknutí na tlačítko **ověřit doručovací adresu**, dojde k otevření widget HD, kde můžete doručovací adresu upřesnit. Adresu můžete vybrat také umístěním špendlíku na mapě. Po kliknutí na tlačítko **Potvrdit vybranou adresu**. Plugin ji uloží a použije jako adresu doručení u zásilky. Výhodou je, že u takto ověřené adresy, bude rozdělena ulice a číslo popisné, což někteří dopravci již vyžadují. 

![12 overeni adresy widget](https://user-images.githubusercontent.com/57401091/161021859-410f63a2-3083-4bf4-980b-e60dbd422e3f.png)

**Povinné ověření adresy:**  

Pokud zvolíte povinné ověření adresy, zákazníkovi se v pokladně zobrazí tlačítko **Vyberte místo vyzvednutí** a pod nim nápis **Adresa doručení nebyla ověřena. Ověření adresy doručení u tohoto dopravce je povinné.** V případě, že zákazník klikne na objednat, aniž by ověřil doručovací adresu, zobrazí se mu v pokladně stejná hláška a nebude možné pokračovat v objednání. Zákazník tedy bude nucen ověřit adresu a až pak definitivně objednat.  

**Dobrovolné ověření adresy** 

Zvolíte-li možnost dobrovolné ověření adresy, zákazník nebude nucen doručovací adresu ověřit. Může tedy po zadání doručovací adresy kliknout na tlačítko **Ověřit doručovací adresu** nebo na tlačítko **objednat**, které ho pustí dále. 

**Nepoužívat ověření adresy **

Tlačítko ověřit doručovací adresu se zákazníkovi v tomto případě v pokladně vůbec nezobrazí. 

**Výdejní místa - použití widgetu v6** 

V případě použití dopravy na výdejní místo, se zákazníkovi v pokladně zobrazí tlačítko **Vyberte místo vyzvednutí**. Kliknutím na toto tlačítko si klient zobrazí widget v6, ve kterém si může vybrat požadované výdejní místo. Zobrazení výdejních míst závisí na nastavení povolených zemí, které lze editovat ve Vaší klientské zóně v části **Informace o uživateli** v podsekci **Nastavení povolených poboček**. 

![12 1 vybrane vydejni mist](https://user-images.githubusercontent.com/57401091/161022890-df42f51c-98cb-43de-9a97-d143ac6cc342.png)

![12 2 vybrat vydejni misto](https://user-images.githubusercontent.com/57401091/161022926-1221a592-eaa9-4fc6-8733-4e4af223d474.png)

POZNÁMKA: Tento widget zobrazuje výdejní místa zásilkovny i výdejní místa externích dopravců, pokud je máte povolené ve Vaší klientské zóně. Povolení externích výdějných míst se projeví během několika hodin po aktivaci.

![12 3  ext vydajne miesta](https://user-images.githubusercontent.com/57401091/161023606-b37422e4-519a-49e9-ba79-86ad24b0769a.png)

**Klikněte na tlačítko uložit změny.**

![13 dopravce-nastaveni](https://user-images.githubusercontent.com/57401091/161024150-fe3e112d-2341-4ad8-99b8-2ee0784154f8.png)

Toto nastavení je třeba provést pro každou zemi, do které chcete expedovat pomocí Zásilkovny. Po ukončení nastavení máte plugin Zásilkovny připraven k použití. Můžete expedovat.

# Práce s pluginem

Abyste se s pluginem co nejlépe sžili, provedeme Vás vším, co byste měli znát. 

Práce s pluginem jako takovým zahrnuje hlavně zpracovávání objednávek a případné úpravy dat na základě zpětné vazby z našeho systému. 

Záložka **WooCommerce - objednávky** obsahuje seznam veškerých objednávek podaných ve Vašem eshopu. V případě objednávek s dopravou přes Zásilkovnu se u objednávek propíše do sloupce **Výdejní místo či přepravce** název výdejního místa, kam zásilka směřuje či název přepravce zvoleného k přepravě.  

Zároveň ve sloupci **Zásilkovna** uvidíte ikony, skrze které lze s objednávkami jednoduše interagovat. 

![14 objednavka](https://user-images.githubusercontent.com/57401091/161025250-146f456b-f37a-4c32-911a-e6bbe3224693.png)

V této záložce je možné měnit data objednávek, odeslat je do systému Zásilkovny a následně vygenerovat štítek, který bude třeba nalepit na zásilku.

## Podání zásilky: 

Podání zásilky odešle data do systému Zásilkovny a zásilka se objeví ve Vaší klientské sekci v seznamu podaných zásilek. 

Zásilky lze podat hromadnou akcí, nebo pro každou zásilku individuálně.  

## Hromadné akce:  

Hromadná akce provede jednu z akcí, pro všechny zásilky které zaškrtnete. Akci vyberete v menu vlevo nahoře nad objednávkami. Pro provedení vybrané akce je nutno kliknout na tlačítko Použít. 

![15 hromad akce](https://user-images.githubusercontent.com/57401091/161025537-e1f73a4a-d69d-4c96-9898-112a9ad1c969.png)

V této sekci Vám po nainstalování pluginu Zásilkovny přibyly čtyři nové položky. V krátkosti si každou z nich vysvětlíme. 

### Podat zásilky do Zásilkovny 

Tato akce odešle data zvolených objednávek do Zásilkovny. Zároveň vrací pod nadpisem **Objednávky** odpověď, zda se podání zásilky zdařilo nebo ne, spolu s barevným pruhem značícím úspěch (zelený) nebo chybu (červený). Více informací o řešení chyb naleznete v sekci **Nejčastější problémy**).  

![16 nope](https://user-images.githubusercontent.com/57401091/161026022-37edf0b9-4fad-4fb1-9874-cab1fc87ae69.png)

![17 yep](https://user-images.githubusercontent.com/57401091/161026036-683583ba-2725-4b11-be3d-3dc8a626b93a.png)

### Tisk štítků 

Po podání zásilky do našeho systému je třeba pro ni vygenerovat štítek, který následně nalepíte na zásilku. Toto tlačítko vygeneruje štítky pouze pro zásilky Zásilkovny. 

### Tisk štítků dopravců

Toto tlačítko Vám vygeneruje přímé štítky dopravce.  

## Individuální zpracování objednávek: 

U jednotlivých zásilek lze provést veškeré potřebné akce pro běžné fungování za pomoci kliknutí na ikony, které se zobrazují ve sloupci **Zásilkovna**. 

![18 ikony](https://user-images.githubusercontent.com/57401091/161026842-57517719-45ad-4188-b968-0ea653778998.png)

**Vysvětlíme si tedy funkce jednotlivých ikon:**

![19exclam](https://user-images.githubusercontent.com/57401091/161028211-5b5da5c4-fa70-481d-8852-ef1cde6be5c6.png)

Ikona vykřičníku upozorňuje na to, že u objednávky nemáte zadanou hmotnost. Tento údaj je pro podání do systému Zásilkovny **povinný**. Po rozkliknutí této ikony, můžete tuto hodnotu zadat a potvrdit tlačítkem **Uložit**.	

![20 hmotnost](https://user-images.githubusercontent.com/57401091/161028779-b9c60e08-8063-46cc-b090-2eaeb471e446.png)

![21 tuzka](https://user-images.githubusercontent.com/57401091/161028830-607e4894-637a-45b2-8c42-8e927ad44560.png)

V případě, že se zobrazuje ikona tužky, není třeba nic upravovat, zásilka má vypočtenou hmotnost z celkové hmotnosti zboží v objednávce a hmotnosti obalového materiálu, pokud jste ji vyplnili v nastavení pluginu. 

Po rozkliknutí Vám ikona tužky umožní upravit zadanou hmotnost. Taktéž je změnu hodnoty potřebné potvrdit tlačítkem **Uložit**. 

![22 sipka](https://user-images.githubusercontent.com/57401091/161029014-6690b0ba-e388-4623-9c25-223781fee34d.png)

Ikona s šipkou slouží pro podání zásilky do systému Zásilkovny. Tato akce vrací pod nadpisem Objednávky odpověď, zda se podání zásilky zdařilo nebo ne, spolu s barevným pruhem značícím úspěch (zelený) nebo chybu (červený). Více informací o řešení chyb naleznete v sekci Nejčastější problémy. 

![24 yep](https://user-images.githubusercontent.com/57401091/161029572-590b2f64-c009-4e6b-884c-c7fc6d9cd574.png)

![23 nope](https://user-images.githubusercontent.com/57401091/161029574-014fab8e-6bfd-4974-8b3d-c6281ebc26fc.png)

Po úspěšném podání zásilky se ve sloupci **Trasovací číslo** zobrazí trasovací číslo zásilky, na které lze kliknout a přenese Vás na trasování dané zásilky. 

![25 trasovani7](https://user-images.githubusercontent.com/57401091/161029855-44ed1afa-9e53-4491-a02f-71097fd6ba4e.png)

![26 sheet](https://user-images.githubusercontent.com/57401091/161029907-0dc0f182-69fd-47f0-a4cc-8e90407b4567.png)

Výběr akcí se po úspěšném podání zásilky do systému Zásilkovny zmenší pouze na jednu ikonu s listem papíru. Přes tuto ikonu lze tisknout jednotlivé štítky pro zásilky. Tento tisk vždy, pokud se jedná o štítek na dopravce, nejdříve zkusí vygenerovat štítek přímý. Pokud se nepodaří vygenerovat přímý štítek dopravce, vygeneruje štítek Zásilkovny, který lze použít také. 

## Úprava dat zásilky

Občas je třeba  některé údaje o zásilce upravit. K úpravě dat se dostanete kliknutím na modrý nápis s číslem objednávky a jménem zákazníka v přehledu objednávek.  

![27 uprava dat](https://user-images.githubusercontent.com/57401091/161033650-75aa7014-9928-48d1-915a-0a1ca91a8cf2.png)

Po kliknutí na objednávku se zobrazí data, (adresa doručení, případně vybrané výdejní místo, hmotnost zásilky, dodací údaje, výčet zboží v objednávce...), která lze editovat tak, jak jste zvyklí.  S instalací pluginu Zásilkovna Vám vpravo přibylo okno, ve kterém můžete upravovat další parametry.

Na této stránce lze provést změnu cílového výdejního místa:

Kliknutí na tlačítko **Vyberte místo vyzvednutí** Vám otevře náš widget v6, ve kterém budete moci zvolit jiné výdejní místo.

![28 uprava zasielky vydajne miesto](https://user-images.githubusercontent.com/57401091/161033870-72bf425d-3270-42d7-963a-fd31c42d6a30.png)

Dále lze na této stránce provést i změnu hmotnosti zásilky a jejích rozměrů.

![29 uprava zasielky hmotnost](https://user-images.githubusercontent.com/57401091/161033971-bb7fbd80-52ca-45ea-9148-31062857f7a6.png)

Veškeré úpravy dat je třeba potvrdit tlačítkem **Aktualizovat**.

![30 uprava zasielky ulozit](https://user-images.githubusercontent.com/57401091/161034260-2fc2edb6-ee26-445f-9f95-2e4a380dfee3.png)

# Nejčastější problémy

## Selhání podání   

Nejčastějším problémem, který se objevuje je, když selže podání zásilky do systému Zásilkovny. Při pokusu o podání zásilky se vrátí chybová hláška s červeným pruhem.

![23 nope](https://user-images.githubusercontent.com/57401091/161029574-014fab8e-6bfd-4974-8b3d-c6281ebc26fc.png)

V tomto případě zásilka pravděpodobně obsahuje data, která z rozličných důvodů nejsou buď naším systémem, nebo přímo dopravcem považována za validní. Bližší informace o tom, co konkrétně se stalo, naleznete v sekci **Zásilkovna - Log**. 

V této sekci se zobrazují odpovědi našeho systému na akce provedené v administraci WooCommerce, které souvisí se Zásilkovnou.   

**POZNÁMKA:** Zobrazuje se posledních 100 záznamů. 

Chyby jsou zvýrazněny tučně a nejčastěji obsahují zprávu "errorMessage":"Failed to validate attributes". Tato zpráva značí, že některá data v objednávce nejsou považována za validní. Za touto zprávou následuje výčet dat, která jsou nevalidní.  

![31 log](https://user-images.githubusercontent.com/57401091/161034762-364c9d4d-493f-4d42-aede-20d11f036065.png)

Nejčastějšími problémy bývá špatně uvedené PSČ, nekorektní formát telefonního čísla adresáta či chybějící hmotnost u zásilky. Všechny tyto chyby lze napravit v detailu zásilky, viz kapitola **Úprava dat zásilky**.  

## Zásilkovna se nenabízí jako možnost dopravy v pokladně:  

Tento problém může vzniknout z několika důvodů:   

1. Zásilkovna není přiřazena jako způsob dopravy v daném regionu. V tomto případě prosím nastavte Zásilkovnu jako metodu přepravy v Zónách dopravy, viz **Nastavení sekce WooCommerce - Doprava**. 

2. Ve vybrané zemi doručení není nastavený žádný dopravce. Náš plugin nabízí způsoby dopravy dle vybrané země doručení v pokladně. V případě že se žádná metoda nezobrazuje, prosím překontrolujte zda máte dopravce v dané zemi správně nastavené a aktivované dle kapitoly **Nastavení dopravců**. 

3. Celková hmotnost zboží v košíku a obalových materiálů překračuje váhová pravidla pro dopravce v dané zemi. Náš plugin počítá cenu dopravy na základě váhových pravidel nastavených u daného dopravce (do těchto výpočtů se zahrnuje i hmotnost obalového materiálu nastavená v **Zásilkovna - nastavení**).V případě překročení těchto váhových pravidel, přestane dopravce nabízet.  

## Účet není schválen 

Pokud ještě nemáte schválený účet, ale snažíte se odeslat zásilku do Zásilkovny, dostanete chybu a v logu uvidíte hlášku, že zadáváte špatné heslo API. Schválení účtu obvykle trvá 2-3 pracovní dny. Po schválení Vašeho účtu budete informováni e-mailem. 

![32 nespravne API heslo](https://user-images.githubusercontent.com/57401091/161035486-490c6203-dedb-4e97-89be-9ca2f8f0f70d.png)

# Podpora pluginů a témat třetích stran
Dlouhodobě se snažíme náš plugin vylepšovat, aby byl co nejvíce kompatibilní s pluginy / tématy třetích stran.

## Cookies and Content Security Policy
Autor: Jonk @ Follow me Darling

Nesprávně nakonfigurovaný tento plugin způsobí, že se v pokladně nezobrazuje tlačítko pro Výběr výdejního místa. 

Pro plnou funkčnost pluginu Zásilkovny s pluginem Cookies and Content Security Policy je potřeba ho dokonfigurovat takto:

Administrace -> Menu Nastavení -> podmenu Cookies and Content Security Policy -> záložka Domény -> sekce Vždy povolit

Do textových polí **Skripty** a **Rámy** vložit 
```
https://widget.packeta.com
https://hd.widget.packeta.com
```
a potvrdit úplně dole na stránce tlačítkem **Uložit změny**.

[[/images/cz/Cookies_and_Content_Security_Policy_1800x956_hilights.png|Nastavení]]

# Časté dotazy

## Jaká je minimální požadovaná verze WordPress a verze PHP ?

Abychom mohli využívat moderní postupy při vývoji a funkce pluginu i nadále rozšiřovat, je potřeba plugin provozovat na WordPress 5.3+ a PHP 7.2 - 7.4. Plugin v současné době nepodporuje PHP 8.

## Je plugin zdarma ?

Ano. Všechny funkce pluginu jsou poskytovány zdarma. Není potřeba zakoupit žádná prémiová rozšíření.

## Chybí mi nějaká funkce, co mám dělat 

Na přidávání nových funkcí průběžně pracujeme.Pokud by jste uvítali nějakou další funkci, napište nám.

Budete-li potřebovat jakkoliv pomoci s řešením problémů při používání našeho pluginu, prosím kontaktujte naši technickou podporu na [technicka.podpora@zasilkovna.cz](mailto:technicka.podpora@zasilkovna.cz). 

# Roadmap
Co chystáme:
* výběr výdejního místa při ručním vytvoření objednávky v administraci
* možnost změny přepravce Zásilkovny u již existující objednávky (např. objednávku na výdejního místo chcete změnit na doručení na adresu)
* automatické zjištění aktuálního stavu zásilky
* možnost automatické změny stavu objednávky podle stavu zásilky
* vytváření reklamačního asistenta
* vyplnění celních deklarací a odesílání zásilek i do zemí mimo EU
