---
layout: article
title: Évolutions du mot clef auto
permalink: articles/cpp/auto
category: cpp
logo: cpp.svg
background: corridor4.webp
seo:
  title: "Maîtriser complètement auto en C++" # "Évolutions du mot clef auto du C++98 à C++26"
  description: "Toutes les utilisations, évolutions, cas particuliers, pièges et bonnes pratiques du mot clef auto en C++."
published: true
reviewers:
  - name: Arthur Laurent (Arthapz)
    link: https://github.com/Arthapz
  - name: Gabin Lefranc (Gly)
    link: https://github.com/glcraft
---

Le mot clef ``auto`` de C++98 à C++26, ses **avantages** et ses différents comportements **selon la version** et le contexte.

{% reviewers %}

## Automatic storage duration specifier (avant C++11) (obsolète)

En langage C, ``auto`` (pour "**Automatic Storage Duration**") sert à spécifier qu'une variable a une **portée locale** à son bloc de code (**scope**).

C'est à dire, faire que la variable soit **supprimée à la sortie du scope**, contrairement aux variables globales ou statiques.

{% highlight c %}
void print42()
{
	auto int number = 42;
	printf("%d\n", number);
}
// La variable number n'existe pas en dehors de la fonction print42()
{% endhighlight %}

Dans les premières versions du langage C (Le ["C K&R"](/articles/cpp/history_and_philosophy#c-kr)), il était obligatoire de déclarer explicitement les variables locales avec ``auto``.

Dès l'arrivée du [C ANSI (C89)](/articles/cpp/history_and_philosophy#c-ansi-c89) en 1989, le comité de standardisation créé pour l'occasion décide de rendre les variables locales ``auto`` par défaut et le mot clef ``auto`` **optionnel**, le rendant par conséquent **redondant** et **inutile** à renseigner explicitement.<br>
Il reste cependant supporté dans les versions suivantes du C pour des raisons de rétrocompatibilité.

En C++, ``auto`` avait la même signification jusqu'au C++11.<br>
Mais cette utilisation du mot clef ``auto`` **était déjà largement obsolète bien avant l'introduction du C++11**.

A partir de C++11, le mot clef ``auto`` se voit attribuer une autre signification pour faire de l'**inférence de types**.

{% gif /assets/images/articles/c++/almost_always_auto/person-of-interest-stare.gif %}

## Placeholder type specifiers (depuis C++11)

A partir de C++11, le mot clef ``auto`` change de rôle pour permettre la déduction de types dans des initialisations ([proposal](https://wg21.link/N1984)).<br>

{% highlight cpp %}
auto a = 1; // int
auto b = 2u; // unsigned int
auto c = "foo"; // const char*
auto d = std::string{"bar"}; // std::string
auto e = std::size(d); // std::size_t
auto f = 3uz; // std::size_t
auto g = { 1, 2, 3 }; // std::initializer_list<int>
auto h = std::array{ 1, 2, 3 }; // std::array<int, 3>
auto i = nullptr; // std::nullptr_t
{% endhighlight %}

> Les [literals](/articles/cpp/literals) facilitent le typage lors de l'initialisation de variables.

On parle ici d'**inférence de type**, un mécanisme permettant de **déduire le type à la compilation**.<br>
Ici, ``auto`` prend le type de l'expression à droite du signe égal.<br>
Contrairement à ``var`` ou ``let`` en JavaScript (typage dynamique), ``auto`` **n'offre aucune flexibilité au runtime** quant au type d'une variable.<br>
En C++, écrire ``auto a = 1;`` revient exactement à écrire ``int a = 1;``. Le typage en C++ reste statique.

{% gif /assets/images/articles/c++/almost_always_auto/person-of-interest-deduction.gif %}

> Bien qu'il semble être une nouveauté moderne, ce mécanisme d'inférence aurait dû faire partie du langage dès ses origines (et même avant C++98). Nous verrons [**pourquoi son introduction a été retardée de plus d'une décennie**](#petite-histoire-et-philosophie).

> Le langage C a effectué le même changement au niveau de [son mot clef ``auto``](https://en.cppreference.com/w/c/language/auto) en [C23](https://en.cppreference.com/w/c/23) en lui donnant la même fonction qu'en C++11 pour faire de l'**inférence de types** ([proposal](https://open-std.org/JTC1/SC22/WG14/www/docs/n3007.htm)).

### Réduction de la verbosité

L'utilisation de ``auto`` est souvent plébiscitée pour sa **facilité d'écriture** et sa capacité à réduire la verbosité, notamment lors de la manipulation de types complexes comme les **itérateurs** (ex: un itérateur sur un tableau dynamique de chaînes de caractères, ``std::vector<std::string>::iterator``). Au lieu de réécrire intégralement le type retourné par `strings.begin()`, `auto` laisse le compilateur le déduire :

{% highlight cpp %}
// Sans auto
std::vector<std::string> strings;
std::vector<std::string>::iterator it = strings.begin();
{% endhighlight %}

{% highlight cpp %}
// Avec auto
std::vector<std::string> strings;
auto it = strings.begin();
{% endhighlight %}

> Mais au-delà de ce confort, il est important de noter qu'en C++, l'utilisation de ``auto`` répond avant tout à des **besoins** techniques et de conception: [**forcer l'initialisation**](#auto-force-linitialisation) (obligatoire avec ``auto``), [**éliminer les conversions implicites**](#clarifie-les-appels-effectués) (en traquant le type exact), [**lever des ambiguïtés syntaxiques**](#most-vexing-parse) (via la syntaxe *left-to-right*), [**typer les lambdas**](#typer-une-lambda), [**décomposer des objets**](#structured-binding-declaration-depuis-c17), [**réduire la verbosité**](#réduction-de-la-verbosité) ou encore faciliter la [**programmation générique**](/articles/cpp/programmation_generique) par la [**propagation des types**](#abbreviated-function-template-depuis-c20).

### Pointeurs et propriétés cvref

Par défaut, ``auto`` ne récupère pas les propriétés **cvref** (``const``/``volatile``/``reference``) de la valeur qui lui est assignée.
Il faut penser à bien les renseigner pour **éviter les copies inutiles**.

{% highlight cpp %}
const std::string& Object::get_name() const;

auto string0 = object.get_name(); // string0 prend une copie
const auto& string1 = object.get_name(); // string1 prend une référence constante
{% endhighlight %}

Le ``*`` des raw-pointers est bien déduit par le mot clef ``auto``, mais il est préférable de l'expliciter en écrivant ``auto*``.

{% highlight cpp %}
auto string = std::string{"Hello World"};
auto c_string0 = std::data(string); // c_string0 est de type char*
auto* c_string1 = std::data(string); // c_string1 est de type char*
{% endhighlight %}

L'usage explicite de ``auto*`` permet de signaler de manière claire que vous travaillez avec des raw-pointers, ce qui peut améliorer la lisibilité du code.

---

Deux termes sont parfois utilisées: [**auto to stick**](#auto-to-stick) et [**auto to track**](#auto-to-track).<br>
Il est bon de les aborder pour **comprendre l'intérêt** de cette nouvelle écriture.

> **auto to stick** et **auto to track** ne sont que des terminologies **informelles** décrivant l'intention du développeur.<br>
> Les deux usages reposent sur exactement **les mêmes règles de déduction**. Il ne s'agit pas de mécanismes fondamentalement différents.

### auto to stick

Lorsque le mot clef ``auto`` sert à **affecter directement une valeur** à une variable, on appelle ça "**auto to stick**".<br>
On reconnait cette écriture par la présence directe d'un **literal** ou un **constructeur** à droite du signe égal.

Exemples:
{% highlight cpp %}
auto number = 1; // int
auto cString = "hello"; // const char*
auto string = std::string{"hello"}; // std::string
{% endhighlight %}

Si vous développez déjà en C++ sans utiliser ``auto``, cette écriture vous fait peut être grincer des dents.<br>
Les développeurs C++ ont toujours été habitués à l'écriture historique des définitions et déclarations de variables comme suit:

{% highlight cpp %}
int number = 1;
const char* cString = "hello";
std::string string = "hello";
{% endhighlight %}

ou encore (pour ne citer que quelques écritures possibles):
{% highlight cpp %}
int number(1);
const char* cString("hello");
std::string string("hello");
{% endhighlight %}

Cette nouvelle écriture, avec **auto to stick**, est souvent jugée inutilement verbeuse à premier abord, notamment lorsqu'on appelle explicitement un constructeur.

{% highlight cpp %}
std::string string1 = "Hello";
std::string string2("Hello");
auto string3 = std::string{"Hello"}; // Pourquoi s'encombrer d'un "auto" en plus du type std::string !? 😵‍💫
auto string3 = "Hello"s; // 👍
{% endhighlight %}

Au-delà de son écriture qui peut parfois être légèrement plus verbeuse, **auto to stick** présente de nombreux avantages.<br>
Nous allons voir ces points après avoir vu **auto to track**.

### auto to track

Lorsque le mot clef ``auto`` sert à déduire le type de la variable **à partir du type de retour d'une fonction**, on appelle cela "**auto to track**".

Exemples:
{% highlight cpp %}
auto size = std::size(string); // std::size_t
auto data = std::data(string); // const char*
{% endhighlight %}

C'est également le cas lorsqu'on appelle un opérateur. En C++, les opérateurs qui n'impliquent pas deux types primitifs sont des fonctions:

{% highlight cpp %}
auto string2 = string1 + '!'; // std::string + char = std::string
{% endhighlight %}

Ici, le compilateur détermine [quel ``operator+``](https://en.cppreference.com/cpp/string/basic_string/operator%2B) est appelé en fonction du type des paramètres qui lui sont passés (``string1`` et ``'!'``). Il en déduit qu'il s'agit ici de l'opérateur suivant:
{% highlight cpp %}
template<class CharT, class Traits, class Alloc>
std::basic_string<CharT,Traits,Alloc> std::basic_string<char>::operator+(const std::basic_string<CharT,Traits,Alloc>& lhs, CharT rhs);
{% endhighlight %}
Et du type de retour de cet opérateur, il en déduit le type de notre variable ``string2``.

### left-to-right declaration

Au fil des versions du langage, le C++ a évolué vers une uniformisation des déclarations en **left-to-right**.

Les alias de types:
{% highlight cpp %}
typedef int Integer; // Avant C++11: Integer est un alias pour le type int (right-to-left)
using Integer = int; // Depuis C++11: Ecriture plus intuitive (left-to-right)
{% endhighlight %}

Les fonctions:
{% highlight cpp %}
int sum(int lhs, int rhs); // Avant C++11 (right-to-left)
auto sum(int lhs, int rhs) -> int; // Depuis C++11 (left-to-right)
{% endhighlight %}
Si cela vous intéresse, nous en reparlons [plus tard](#trailing-return-type-depuis-c11).

Et avec ça, la déclaration des variables avec ``auto`` (en left-to-right):
{% highlight cpp %}
auto number = 1;
auto duration = 10s;
auto string = "text"s;
auto* rawPointer = new MyClass{};
auto smartPointer = std::make_unique<MyClass>();
auto lambda = [](auto lhs, auto rhs) { return lhs + rhs; };
{% endhighlight %}

> Le **left-to-right** rend la lecture beaucoup plus naturelle:<br>
> Lorsqu'on décrit une variable, on dit "Une variable ``duration`` qui vaut 10 secondes.".<br>
> On ne dit pas "En secondes, une variable ``duration`` qui vaut 10."

### ``auto`` force l'initialisation

Sans ``auto``, il est possible de **déclarer des variables sans les initialiser**.

{% highlight cpp %}
char c;
int number;
std::string string;
MyClass object;
{% endhighlight %}

Ces déclarations sont problématiques car sur des types primitifs ou n'ayant pas de constructeur par défaut, **[elles provoquent des UB](/articles/cpp/uniform_initialization#variable-déclarée-mais-pas-initialisée)**. Ca représente donc un **risque d'erreurs non négligeable**.

En déclarant les variables avec ``auto``, il n'est **plus possible d'oublier une initialisation**.<br>
Etant un des UB les plus fréquents en C++, ça représente un argument majeur pour l'adoption de cette syntaxe.

{% highlight cpp %}
auto c = 'c';
auto number = 42;
auto string = ""s;
auto object = MyClass{};
{% endhighlight %}

Notez aussi que ``auto`` peut être facilement couplé avec **[l'uniform initialization](/articles/cpp/uniform_initialization)** permettant là aussi d'**éviter des erreurs** en C++.

### Clarifie les appels effectués

Bien que le code suivant ressemble à un ``operator=``, il n'en est rien:
{% highlight cpp %}
MyClass variable = "Hello";
{% endhighlight %}

Il s'agit d'un **appel à un constructeur** de manière **implicite**. Plus précisément une **conversion implicite**.

Ca revient à écrire:
{% highlight cpp %}
MyClass variable("Hello");
{% endhighlight %}

Ca ne se voit pas immédiatement, et c'est pour cela qu'on parle d'appel **implicite**.<br>
Ce n'est pas un appel explicitement demandé par le développeur.

Cette seconde écriture peut être déroutante, notamment si on compare à la construction d'objets dans d'autres langages.

Une **autre manière** d'expliciter l'appel au constructeur serait de la manière suivante:
{% highlight cpp %}
MyClass variable = MyClass("Hello");
MyClass variable = MyClass{"Hello"}; // Ou avec l'uniform initialization
{% endhighlight %}

Et avec ``auto`` pour éviter les répétitions inutiles:
{% highlight cpp %}
auto variable = MyClass("Hello");
auto variable = MyClass{"Hello"}; // Ou avec l'uniform initialization
{% endhighlight %}

Ici, l'appel au constructeur devient **nettement plus clair** et ``auto`` **garantit qu'aucune conversion implicite n'ait lieu**.

### Most vexing parse

Quel est le type de ``number`` dans le code suivant ?
{% highlight cpp highlight_lines="3" %}
void function()
{
	int number();
}
{% endhighlight %}

Une variable de type ``int`` ? Non, c'est une fonction qui ne prend aucun argument et qui retourne un ``int``.

Et ici, quel est le type de ``foo`` ?
{% highlight cpp highlight_lines="3" %}
void function(double number)
{
	int foo(int(number));
}
{% endhighlight %}

Est-ce un nombre de type ``int``, initialisé en lui fournissant ``number`` casté en ``int`` (avec ``int(number)``) ?

Non, c'est une fonction ayant pour signature ``int foo(int);``.<br>

> Le langage C **autorise les parenthèses superflues autour des paramètres** des fonctions.
{: .block-warning }

En réalité nous sommes ici dans une situation d'**ambiguïté** entre **deux manières différentes** d'interpréter une définition (**variable** ou **fonction**).

Face à cette ambiguïté, **le compilateur choisit toujours de considérer ces déclarations comme étant des fonctions**.

> Si les warnings (``-Wvexing-parse``) sont activés sur votre compilateur, celui-ci devrait être assez explicite quant à la raison de cette ambiguïté.

Etant donné que c'est particulièrement **trompeur** et que ça peut induire des **bugs difficiles à identifier**, il est utile de **lever l'ambiguïté** en optant pour une autre écriture.

Pour **forcer l'interprétation en variable**, on peut utiliser l'[uniform initialization](/articles/cpp/uniform_initialization) qui se propose entre autres comme une manière de résoudre les situations de most vexing parse.
{% highlight cpp highlight_lines="4" %}
void function()
{
	// int number();
	int number{};
}
{% endhighlight %}

Ou dans le cas d'un cast, faire appel à ``static_cast``:
{% highlight cpp highlight_lines="4" %}
void function(double number)
{
	// int foo(int(number));
	int foo(static_cast<int>(number));
	int bar{static_cast<int>(number)}; // Peut-être combiné avec l'uniform initialization
	int toto{int{number}}; // Ou juste avec l'uniform initialization
}
{% endhighlight %}

La déclaration des variables avec ``auto`` permet de **prévenir ce genre d'ambiguïté** en gardant un code clair grace à sa syntaxe [left-to-right](#left-to-right-declaration):
{% highlight cpp highlight_lines="3 4" %}
void function()
{
	auto foo = int();
	auto bar = int{}; // Et avec l'uniform initialization
}
{% endhighlight %}

{% highlight cpp highlight_lines="3" %}
void function(double number)
{
	auto foo = int{number}; // cast le double en int
}
{% endhighlight %}

### Typer une lambda

``auto`` permet également de typer une lambda.<br>
En effet, en C++ **chaque lambda a un type unique qui lui est propre**, et ce, même si plusieurs lambdas ont la même signature.<br>
Ecrire explicitement leur type est donc impossible.
L'utilisation du mot clef ``auto`` **est le seul moyen de typer une variable contenant une lambda**:

{% highlight cpp %}
auto sum = [](int lhs, int rhs) -> int { return lhs + rhs; };
{% endhighlight %}

#### Lambdas génériques (depuis C++14) {#lambdas-generiques-depuis-c14}

Depuis C++14, l'utilisation de ``auto`` dans la liste des paramètres d'une lambda permet de définir une **lambda générique** ([N3649](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3649.html)):

{% highlight cpp %}
auto print = [](auto value) { /* ... */ };
{% endhighlight %}

Sous le capot, le compilateur génère une [*closure*](/articles/cpp/lambdas#concept-closure) dont l'opérateur d'appel est une fonction templatée:

{% highlight cpp %}
struct Closure
{
	template<typename T>
	auto operator()(T value) const { /* ... */ }
};
{% endhighlight %}

Il s'agissait historiquement de la **toute première apparition** du mot-clé ``auto`` en guise de paramètre en C++, avant [leur support dans les fonctions (C++20)](#abbreviated-function-template-depuis-c20).<br>
Le [comité WG21](/articles/cpp/history_and_philosophy#comite-iso-wg21) l'a d'abord autorisé pour les lambdas lors du meeting de Bristol en avril 2013 ([compte-rendu officiel du comité ISO N3681](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3681.html), [rapport d'Herb Sutter](https://herbsutter.com/2013/04/20/trip-report-iso-c-spring-2013-meeting/)[²](https://isocpp.org/blog/2013/04/trip-report-iso-c-spring-2013-meeting)) car l'impact était [strictement restreint à la classe closure locale générée](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3649.html) (via une dérogation ciblée dans la section de la norme [[temp.mem]](https://eel.is/c++draft/temp.mem) autorisant les templates membres uniquement pour les types closure).<br>
En revanche, [il faudra attendre 6 ans de plus](#pourquoi-6-ans-apres-les-lambdas-generiques) et le C++20 ([P1141R2](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1141r2.html)) pour que cette syntaxe soit étendue aux fonctions ordinaires sous le nom d'[**abbreviated function templates**](#abbreviated-function-template-depuis-c20).

> Attention, le mot clef ``auto`` est bien [**différent pour les paramètres de fonctions et de lambdas**](#comparaison-lambda-generique-abbreviated-template) (où il introduit un **paramètre template** et un **type dépendant**). On aborde ce point [plus bas](#abbreviated-function-template-depuis-c20) ainsi que le [piège des types dépendants et la syntaxe ``variable.template function<T>()``](#piege-types-dependants-auto-template).
{: .block-warning }

### Common type deduction

Lorsqu'un type dépend de plusieurs expressions, l'utilisation de ``auto`` permet au compilateur de déduire le [type commun](/articles/cpp/type_traits#type_commun) entre les différentes expressions possibles.

Par exemple, dans le cas d'une ternaire où ``c`` peut se voir attribuer la valeur de ``a`` ou de ``b`` selon une condition:
{% highlight cpp %}
auto c = (a < b) ? a : b;
{% endhighlight %}

Si ``a`` et ``b`` sont de types différents, le mot clef ``auto`` permet de déduire automatiquement le [type commun](/articles/cpp/type_traits#type_commun) de ces deux expressions.

{% highlight cpp %}
auto a = 10; // int
auto b = 3.14; // double

auto c = (a < b) ? a : b; // Type commun entre int et double (double)
{% endhighlight %}

Équivaut à:
{% highlight cpp %}
auto a = 10; // int
auto b = 3.14; // double

std::common_type_t<int, double> c = (a < b) ? a : b; // double
{% endhighlight %}

Ici, le type commun de ``int`` et ``double`` est le type ``double``, car un ``double`` peut être construit à partir d'un ``int`` mais l'inverse n'est pas possible directement.

{% row %}
{% highlight cpp %}
double a = 10; // int vers double: Ok
int b = 3.14; // double vers int: Erreur
{% endhighlight %}

{% highlight console %}
<source>:9:27: error: implicit conversion from 'double' to 'int' changes value from 3.14 to 3 [-Werror,-Wliteral-conversion]
    9 |         int b = 3.14;
{% endhighlight %}
{% endrow %}

### Multiples déclarations

Lorsqu'on écrit:
{% highlight cpp %}
int number1 = 1, number2 = 2; // number1 et number2 sont de type int
{% endhighlight %}
On déclare simultanément deux variables de type ``int``, comme si l'on avait fait deux déclarations séparées:
{% highlight cpp %}
int number1 = 1;
int number2 = 2;
{% endhighlight %}

De la même manière avec ``auto``, le compilateur doit déduire le même type identique à toutes les variables d'une déclaration multiple.
{% highlight cpp %}
auto number1 = 1, number2 = 2; // number1 et number2 sont de type int
auto number = 1, string = "Hello World!"; // error: 'auto' deduced as 'int' in declaration of 'number' and deduced as 'const char *' in declaration of 'string'
{% endhighlight %}

Et contrairement au [cas des ternaires](#common-type-deduction), ``auto`` ne déduit pas un [type commun](#common-type-deduction) dans les déclarations multiples.
{% highlight cpp %}
auto number1 = 1, number2 = 1.2; // error: 'auto' deduced as 'int' in declaration of 'number1' and deduced as 'double' in declaration of 'number2'
{% endhighlight %}

Les propriétés cvref étant dissociées de ``auto``, il est possible d'avoir dans une même déclaration multiple plusieurs types qui ne varient que par leurs propriétés cvref.
{% highlight cpp highlight_lines="2" %}
auto number = 1;
auto value = number, &reference = number, *pointer = &number;
{% endhighlight %}

Les variables déclarées plus tôt dans une même déclaration multiple sont immédiatement utilisables.
{% highlight cpp %}
auto lhs = 21, rhs = 2, result = lhs * rhs;
{% endhighlight %}

### ``auto`` couplé aux templates

Ne pas renseigner explicitement le type d'une variable peut permettre une plus grande généricité, notamment dans des templates.

Prenons ce code pour illustrer:
{% highlight cpp linenos highlight_lines="4" %}
void printFirstValue(const std::vector<int>& container)
{
	if (std::empty(container)) return;
	int firstValue = container[0];
	std::println("{}", firstValue);
}

int main()
{
	auto vector = std::vector{1, 2, 3};
	printFirstValue(vector);
}
{% endhighlight %}

Ici, le type de ``firstValue`` est écrit explicitement. Si nous transformons la fonction ``printFirstValue`` en template pour la rendre générique, il faudra revoir tout le code de cette fonction pour en ajuster les types.
{% highlight cpp linenos highlight_lines="5" %}
template<class T>
void printFirstValue(const std::vector<T>& container)
{
	if (std::empty(container)) return;
	T firstValue = container[0];
	std::println("{}", firstValue);
}

int main()
{
	auto vector = std::vector{1, 2, 3};
	printFirstValue(vector);
}
{% endhighlight %}

Nous n'aurions pas eu à modifier le corps de la fonction si celle-ci utilisait ``auto`` pour permettre que le type de ``firstValue`` soit inféré à partir de son initialisation.
{% highlight cpp linenos highlight_lines="5" %}
template<class T>
void printFirstValue(const std::vector<T>& container)
{
	if (std::empty(container)) return;
	auto firstValue = container[0]; // firstValue prend un type différent selon le type de container passé en paramètre
	std::println("{}", firstValue);
}

int main()
{
	auto vector = std::vector{1, 2, 3};
	printFirstValue(vector);
}
{% endhighlight %}

Avec cette écriture simplifiant grandement l'utilisation de templates, ``auto`` nous permet écrire plus souvent du code par rapport à des interfaces plutôt qu'à des types concrets, rendant l'ensemble des fonctions plus génériques.

### Faciliter les migrations d'API

Un autre avantage **majeur** à généraliser ``auto`` est de **protéger le code appelant** lorsqu'une bibliothèque fait évoluer le type de retour de ses fonctions.

Un cas d'école est la transition de **Qt 5 vers Qt 6** sur la taille des conteneurs :
- En **Qt 5**, [`QList::size()`](https://doc.qt.io/archives/qt-5.15/qlist.html#size) retournait un ``int`` ([généralement **32 bits**](/articles/cpp/size#dépendance-à-labi-et-au-modèle-de-données) **signé**).
- En **Qt 6**, [`QList::size()`](https://doc.qt.io/qt-6/qlist.html#size) retourne désormais un [`qsizetype`](/articles/cpp/size#le-cas-particulier-de-qt-qsizetype) (entier signé sur 64 bits sur les plateformes 64 bits), un type qui a lui-même évolué entre [Qt 5](/articles/cpp/size#qsizetype-en-qt5) (où il dépendait de `sizeof(std::size_t)`) et [Qt 6](/articles/cpp/size#qsizetype-en-qt6) (où il est devenu un alias de `ptrdiff_t`).

{% highlight cpp %}
// Fragile lors d'une montée de version Qt 5 -> Qt 6 :
int size = list.size(); // En Qt 6 : troncature potentielle et warning (-Wshorten-64-to-32)

// Robuste : s'adapte automatiquement au type de retour (int en Qt 5, qsizetype en Qt 6)
auto size = list.size();
{% endhighlight %}

Ne pas utiliser ``auto`` ici vous expose également à des [**conversions implicites**](#oublier-une-conversion-explicite), là où ``auto`` garantit de **toujours** récupérer **le type exact** retourné par la fonction.

Cet avantage ne concerne d'ailleurs pas uniquement les bibliothèques tierces : il protège tout autant vos **propres appels de fonctions internes** si leurs types de retour viennent à évoluer.<br>
Cela va également de pair avec la [**propagation complète des types**](#propagation-complete-des-types) : en combinant ``auto`` en retour et en paramètre avec des concepts, vos fonctions s'adaptent aux types de l'appelant sans lui imposer ceux de la bibliothèque.

Pour approfondir l'historique de `qsizetype` et ses frictions avec `std::size_t`, consultez [l'article sur `std::size_t`](/articles/cpp/size#le-cas-particulier-de-qt-qsizetype).

### auto dans les boucles for

L'utilisation de ``auto`` dans les **range-based for loops** est devenue une **pratique idiomatique** en C++ moderne. Elle permet d'écrire des boucles de manière générique, sans avoir besoin de connaître le type exact des éléments du conteneur, tout en améliorant la lisibilité. Cependant, il faut être vigilant quant aux copies inutiles.

{% highlight cpp %}
// Copie chaque élément (à éviter pour les types lourds)
for (auto value : container) {}
{% endhighlight %}

{% highlight cpp %}
// Référence constante (recommandé par défaut)
for (const auto& value : container) {}
{% endhighlight %}

L'utilisation de ``auto&`` permet de modifier les éléments du conteneur pendant l'itération.

### auto et std::initializer_list

Un point d'attention particulier concerne la déduction de [`std::initializer_list`](https://en.cppreference.com/w/cpp/utility/initializer_list) (qui représente une liste de valeurs constantes passées entre accolades `{...}`).

{% highlight cpp %}
// Ok: auto déduit std::initializer_list<int>
auto list = {1, 2, 3};
{% endhighlight %}

{% highlight cpp %}
// Erreur: déduction impossible dans une fonction
void f(auto list);

f({1, 2, 3}); // error: cannot deduce 'auto' from braced-init-list
{% endhighlight %}

Cette différence vient du fait que l'**inférence de type pour les variables** ([**Placeholder type specifiers**](#placeholder-type-specifiers-depuis-c11)) a une **règle spéciale** pour les **listes entre accolades**, alors que la **déduction des templates** (utilisée pour les **paramètres ``auto`` de fonctions**) n'en a pas. Pour que cela fonctionne dans une fonction, il faut explicitement demander un **``std::initializer_list<T>``**.

#### L'initialisation uniforme (C++17)

Avant C++17, l'utilisation de l'initialisation uniforme avec ``auto`` pouvait mener à des surprises:

{% highlight cpp %}
auto x = {1}; // std::initializer_list<int>
auto y{1}; // std::initializer_list<int> avant C++17
{% endhighlight %}

Depuis C++17, la règle a été simplifiée ([N3922](https://wg21.link/n3922)) pour rendre le comportement plus intuitif: ``auto y{1}`` déduit désormais un ``int`` grâce à l'**[initialisation uniforme](/articles/cpp/uniform_initialization)**.

L'écriture avec le signe égal (``auto x = {1}``) reste quant à elle dédiée à la création d'une ``std::initializer_list``.

### auto complique la lecture du code?

Les développeurs réticents à utiliser ``auto`` soutiennent que de **ne pas écrire explicitement le type des variables ajoute en charge mentale** pour les développeurs. Forçant à **faire l'effort d'aller vérifier les types de retour des fonctions** pour connaitre le type des variables typées avec ``auto``.

{% highlight cpp highlight_lines="2" %}
auto string = std::string{"hello"};
auto data = std::data(string); // Quel est le type de data ?? 😕
{% endhighlight %}

{% highlight cpp highlight_lines="2" %}
auto string = std::string{"hello"};
std::string data = std::data(string); // On voit immédiatement que data est de type std::string 👍
{% endhighlight %}

Cet argument est pertinent mais je voudrais soulever le fait que **c'est aussi le cas sans ``auto``**. On doit se forcer à vérifier les types de retour des fonctions même si nos variables sont typées **pour prévenir les conversions implicites**:<br>

Dans le code suivant nous avons une conversion implicite à la 2ème ligne:

{% highlight cpp highlight_lines="2" %}
const auto string = std::string{"hello"};
std::string data = std::data(string); // std::string <- const char*
{% endhighlight %}

Ici, la fonction [`std::data`](https://en.cppreference.com/w/cpp/iterator/data) retourne un ``const char*`` (un pointeur vers le tableau de caractères interne de la chaîne), que nous affectons à une variable de type [`std::string`](https://en.cppreference.com/w/cpp/string/basic_string).<br>
Cette affectation appelle **implicitement** le constructeur suivant:

{% highlight cpp %}
std::basic_string<CharT, Traits, Allocator>(const CharT* s, const Allocator& alloc = Allocator());
{% endhighlight %}

{% highlight cpp highlight_lines="2" %}
const auto string = std::string{"hello"};
auto data = std::data(string);
{% endhighlight %}

``std::data(const std::string&)`` retourne un ``const char*``, donc la variable ``data`` est de type ``const char*``. Nul besoin de chercher une conversion implicite.

En réalité, ``auto`` doit être vu comme un **alias** permettant de découper le code en étapes logiques. C'est le même principe que lorsqu'on appelle une fonction imbriquée dans une autre:
{% highlight cpp %}
process(get_data(object));
{% endhighlight %}
Ici, le type transitoire retourné par ``get_data`` n'est pas non plus visible, et cela ne dérange personne. Utiliser ``auto`` pour extraire ce résultat intermédiaire revient au même:
{% highlight cpp %}
auto data = get_data(object);
process(data);
{% endhighlight %}
Cela ne pose pas de problème de "type flou" car, même s'il n'est pas explicite, il est déterminé de manière unique par l'expression.

> Attention cependant: ``auto`` **ne doit pas être utilisé comme un joker** sans connaître le type derrière. Il ne doit pas servir à perdre la maîtrise du code, ce n'est pas son rôle. C'est un outil pour exprimer l'intention, pas pour masquer une méconnaissance de l'architecture.

> Pour faciliter la vérification des types de retour, je vous invite à activer une option dans votre IDE: **L'affichage de la signature des fonctions** lorsqu'on les survole avec la souris.

En écrivant ``std::string data = std::data(string);``, il ne s'agit pas juste de savoir que ``data`` est de type ``std::string``, mais également de **savoir si une conversion à lieu** et de **savoir par quel procédé la valeur est convertie**.<br>
Notamment pour savoir si la conversion implique une **perte de précision**, un changement de **format/encodage** ou un **risque d'erreurs** pouvant arriver pendant la conversion.

> La présence potentielle de conversions à chaque affectation de valeur est une précaution que les développeurs doivent avoir pour s'éviter des surprise.<br>
> Utiliser le **auto to track garantie qu'aucune conversion n'a lieu** lors de la création des variables.<br>

Ca représente selon moi une **réduction de la charge mentale**.

**Si une conversion est souhaitée**, il est préférable de **l'écrire explicitement**.

#### Rendre explicites les conversions

Nous avons le code suivant:

{% highlight cpp highlight_lines="2" %}
auto string = std::string{"hello"};
std::string data = std::data(string); // Conversion implicite de const char* vers std::string
{% endhighlight %}

Nous souhaitons utiliser ``auto`` tout en préservant la conversion de ``const char*`` vers ``std::string``.<br>
Cette conversion peut être écrite explicitement en faisant appel à ``static_cast<T>()``:

{% highlight cpp highlight_lines="2" %}
auto string = std::string{"hello"};
auto data = static_cast<std::string>(std::data(string)); // Conversion explicite
{% endhighlight %}

Ou faire appel directement à son constructeur:

{% highlight cpp highlight_lines="2" %}
auto string = std::string{"hello"};
auto data = std::string{std::data(string)};
{% endhighlight %}

> Notez qu'ici, le type de ``data`` n'est plus compliqué à retrouver puisqu'il est écrit directement à droite du signe égal.

> Attention, comme dit [plus haut](#auto-to-track-complique-la-lecture-du-code), il est important de **vérifier les types de retour des fonctions** pour prévenir toute conversion implicite.<br>
> Et surtout d'**expliciter toute conversion souhaitée**.
{: .block-warning }

Voyons un cas où l'oublis d'une conversion explicite peut se révéler problématique:

#### Oublier une conversion explicite

Par oubli ou méconnaissance de la bibliothèque standard, on peut penser que les deux codes suivants sont identiques:

{% row %}
{% highlight cpp linenos highlight_lines="2" %}
auto bits = std::vector<bool>{0};
[[maybe_unused]] auto bit = bits[0];
bit = true;
std::cout << std::boolalpha << bits[0]; // Affiche "true"
{% endhighlight %}

{% highlight cpp linenos highlight_lines="2" %}
auto bits = std::vector<bool>{0};
[[maybe_unused]] bool bit = bits[0];
bit = true;
std::cout << std::boolalpha << bits[0]; // Affiche "false"
{% endhighlight %}
{% endrow %}

On a pourtant vu plus tôt que ``auto`` ne conserve pas les propriétés cvref d'un type retourné par une fonction. Comment se fait-il que le premier exemple affiche "true" ?

Ici on est face à une particularité de la bibliothèque standard.<br>
Le type [`std::vector<T>`](https://en.cppreference.com/w/cpp/container/vector) est [spécialisé pour le type `bool`](https://en.cppreference.com/w/cpp/container/vector_bool) (afin de [compacter 8 booléens par octet en mémoire](/articles/cpp/std_vector_bool#spécialisation-du-type-stdvectorbool)), ce qui lui donne un **comportement différent** de celui de base.<br>
``std::vector<bool>::operator[]`` **ne retourne pas un ``bool``**, mais un **proxy** permettant de modifier le bit stocké dans le conteneur. Et ce, malgré l'utilisation de ``auto`` sans référence.

> Si ces problématiques autour de **``std::vector<bool>``** vous intéressent, [**un autre article**](/articles/cpp/std_vector_bool#spécialisation-du-type-stdvectorbool) développe ses particularités et vous propose une bien **meilleure alternative** ([``std::bitset``](/articles/cpp/std_vector_bool#stdbitsetn)).

Un moyen d'éviter ce problème consiste à rendre explicite la conversion:

{% highlight cpp linenos highlight_lines="2" %}
auto bits = std::vector<bool>{0};
[[maybe_unused]] bool bit = bits[0]; // Conversion implicite de proxy vers bool
bit = true;
std::cout << std::boolalpha << bits[0]; // Affiche "false"
{% endhighlight %}

{% highlight cpp linenos highlight_lines="2" %}
auto bits = std::vector<bool>{0};
[[maybe_unused]] auto bit = static_cast<bool>(bits[0]); // Conversion explicite
bit = true;
std::cout << std::boolalpha << bits[0]; // Affiche "false"
{% endhighlight %}

> **L'absence de conversions implicites avec ``auto`` force à les expliciter.** Ce qui est une **bonne pratique** pour **éviter les comportements cachés**, **inattendus** et **indésirables**.

Dans ces contextes spécifiques, il est impératif d'**expliciter la conversion** pour déclencher l'évaluation de l'expression.

On retrouve ce même risque avec les **[expression templates](https://en.wikipedia.org/wiki/Expression_templates)** et leur **évaluation paresseuse** (**lazy evaluation**). Le compilateur ne retourne pas le résultat final mais un **proxy** intermédiaire qui stocke des références vers les opérandes pour **retarder le calcul** et **fusionner les opérations**.

{% highlight cpp linenos highlight_lines="10 11 16" %}
struct Number
{
	double value;
	operator double() const { return value; }
};

template<class L, class R>
struct SumProxy
{
	const L& lhs;
	const R& rhs;
	operator double() const { return static_cast<double>(lhs) + static_cast<double>(rhs); }
};

template<class Lhs, class Rhs>
auto operator+(const Lhs& lhs, const Rhs& rhs) { return SumProxy<Lhs, Rhs>{lhs, rhs}; }

int main()
{
	auto result = Number{1.0} + Number{2.0}; // result est un SumProxy
	// Les temporaires sont détruits: result contient des dangling references!
	double value = result; // Comportement indéfini (UB)
}
{% endhighlight %}

Capturer ce proxy avec ``auto`` peut mener à des **dangling references** si les opérandes originaux (souvent temporaires) sont détruits. C'est un cas classique avec des bibliothèques comme [**Eigen**](https://eigen.tuxfamily.org/) ou [**Dlib**](http://dlib.net/):

{% highlight cpp linenos %}
// Erreur: capture un objet interne au lieu du résultat
auto result = matrix1 + matrix2;

// Ok: force l'évaluation via une conversion implicite
MatrixXf result = matrix1 + matrix2;
auto result = MatrixXf{matrix1 + matrix2}; // ou une conversion explicite
{% endhighlight %}

Sans ``auto``, **en laissant la conversion implicite se faire**, un développeur qui relit le code pourrait passer à côté de ce mécanisme primordial qui a lieu sous ses yeux. ``auto`` offre ici l'avantage de forcer ces mécanismes à être rendus explicites.

### Petite histoire et philosophie

Bien que **standardisé en 2011**, le **placeholder type specifier auto** est l'une des fonctionnalités les plus anciennes du langage. **Bjarne Stroustrup** (le créateur du C++) [l'avait déjà implémenté dans **Cfront en 1984**](https://www.stroustrup.com/C++11FAQ.html#auto). Il fut cependant **contraint de le retirer** à l'époque **pour des raisons de compatibilité** avec le langage C.

> Le blocage venait d'une règle héritée du C nommée "**implicit int**": à l'époque, si vous ne précisiez pas de type d'une variable, le compilateur supposait par défaut qu'il s'agissait d'un ``int``. Ainsi, une déclaration comme ``auto x = 7;`` était systématiquement interprétée comme ``auto int x = 7;`` (en utilisant [l'ancien sens de ``auto``](#automatic-storage-duration-specifier-avant-c11-obsolète)), interdisant toute déduction de type à partir de la valeur. Il a fallu attendre que les standards C++98 et C99 interdisent le ``int`` implicite pour libérer la syntaxe.

Selon Stroustrup, ``auto`` n'est pas seulement un outil de confort pour réduire la verbosité, il devient **indispensable** lorsque le type est difficile à connaître ou à écrire.

C'est particulièrement vrai lorsque le type d'une variable dépend de paramètres de templates:
{% highlight cpp %}
template<class T, class U>
void multiply(const std::vector<T>& vt, const std::vector<U>& vu)
{
	auto tmp = vt[i] * vu[i]; // Quel est le type de T * U ?
}
{% endhighlight %}

Ici, le type de ``tmp`` est le résultat de la multiplication d'un ``T`` par un ``U``. Il peut être extrêmement complexe pour un humain de le déterminer (cela peut dépendre de nombreuses spécialisations ou surcharges d'opérateurs), mais le compilateur, lui, le connaît parfaitement dès qu'il instancie la fonction.

> Notez que ``auto`` est avant tout une facilité syntaxique destinée à simplifier l'écriture du code, son introduction n'affecte pas les spécifications de la bibliothèque standard elle-même.

## Trailing return type (depuis C++11)

En C++, le type de retour des fonctions est écrit au début de leur définition/déclaration:

{% highlight cpp %}
int sum(int lhs, int rhs)
{
	return lhs + rhs;
}
{% endhighlight %}

Dans la **grande majorité des langages modernes**, la signature d'une fonction ne commence pas par son type de retour, mais suit une convention **left-to-right** où les paramètres sont déclarés en amont et **le type de retour est relégué à la fin** de la signature:

En [Python](https://docs.python.org/3/library/typing.html) (avec les [type hints](https://peps.python.org/pep-0484/)):
{% highlight py %}
def sum(lhs: int, rhs: int) -> int:
	return lhs + rhs
{% endhighlight %}

En [Rust](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html):
{% highlight rust %}
fn sum(lhs: i32, rhs: i32) -> i32 {
	lhs + rhs
}
{% endhighlight %}

En [TypeScript](https://www.typescriptlang.org/docs/handbook/2/functions.html):
{% highlight ts %}
function sum(lhs: number, rhs: number): number {
	return lhs + rhs;
}
{% endhighlight %}

On retrouve cette même philosophie dans de nombreux autres langages modernes comme [Kotlin](https://kotlinlang.org/docs/functions.html) (``fun``), [Swift](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/functions/) (``func``) ou [Go](https://go.dev/tour/basics/4) (``func``).

On constate ainsi une **convergence générale de l'écosystème**: la signature commence systématiquement par un **mot-clé introductif** (``def``, ``fn``, ``fun``, ``func``, ``function``), suivi du nom de la fonction, de ses paramètres d'entrée, puis du type de retour produit en sortie.

Depuis C++11, [le langage s'inscrit dans cette modernisation en uniformisant ses déclarations en left-to-right](#left-to-right-declaration).

Pour les déclarations et définitions de fonctions, cette syntaxe s'appelle le **trailing return type**:

{% highlight cpp %}
auto sum(int lhs, int rhs) -> int
{
	return lhs + rhs;
}
{% endhighlight %}

Dans cette écriture, **``auto`` n'est pas un type**, mais joue très exactement le rôle de **mot-clé introductif de fonction**, à l'image de ``def`` en Python, ``fn`` en Rust ou ``function`` en TypeScript. Il signale au compilateur et au lecteur qu'une fonction est déclarée, tout en reportant la spécification du type de retour après les paramètres grâce à la flèche ``->``.

> Le **left-to-right** rend la lecture de la signature beaucoup plus naturelle:<br>
> Lorsqu'on décrit une fonction, on dit "Une fonction ``sum`` qui prend deux entiers et qui retourne un entier".<br>
> On ne dit pas "Un entier retourné par une fonction ``sum`` qui prend deux entiers."

> Certains développeurs habitués à la syntaxe préfixe historique du C trouvent parfois cette écriture redondante au premier abord, pensant qu'elle déclare "deux types au lieu d'un" (``auto`` et ``int``).<br>
> Mais ``auto main() -> int`` n'a rien d'absurde : ``auto`` n'y est qu'un introducteur de déclaration, et cette structure aligne le C++ avec les meilleures pratiques ergonomiques de l'écosystème contemporain.
> Le seul défaut qu'on pourrait y voir est que ``auto`` ne se distingue pas vraiment des autres utilisations de ce mot clef. Un nom comme ``func``, ``fn`` ou ``function`` serait plus explicite.
{: .block-warning }

Cette nouvelle écriture apporte plusieurs autres avantages:

### Type de retour dépendant des paramètres

Cette écriture permet entre autre de définir un type de retour qui dépend des paramètres de la fonction, puisque ceux-ci sont connus avant.

{% highlight cpp %}
template<class Lhs, class Rhs>
auto sum(Lhs lhs, Rhs rhs) -> decltype(lhs + rhs)
{
	return lhs + rhs;
}
{% endhighlight %}

> Si vous n'êtes pas familiers avec les templates, passez faire un tour [ici](/articles/cpp/templates).
> Et pour ``decltype(expression)``, c'est [ici](/articles/cpp/value_categories#decltype).

Cela n'est pas possible avec l'ancienne écriture des fonctions:

{% highlight cpp %}
template<class Lhs, class Rhs>
decltype(lhs + rhs) sum(Lhs lhs, Rhs rhs)
{
	return lhs + rhs;
}
{% endhighlight %}

> \<source\>:5:10: **error**: 'lhs' was not declared in this scope;<br>
> \<source\>:5:16: **error**: 'rhs' was not declared in this scope;

Le compilateur comprend les déclarations dans l'ordre dans lequel il les lit. Et comme il lit les fichiers de haut en bas et de gauche à droite, il ne connait pas encore ``lhs`` et ``rhs`` à l'instant où on les utilise dans ``decltype(lhs + rhs)``.

#### Le contournement historique via ``std::declval``

Comment faisait-on alors à l'époque sans le *trailing return type* pour **déduire le type de retour** d'une fonction générique ?

Comme les paramètres formels ``lhs`` et ``rhs`` ne sont **pas encore déclarés** au moment d'écrire le type de retour (en préfixe de la fonction), il était impossible de faire référence à leurs noms. La seule parade historique consistait à simuler des valeurs fictives de ces types au sein d'une expression non évaluée via [``std::declval``](https://en.cppreference.com/w/cpp/utility/declval):

{% highlight cpp %}
template<class Lhs, class Rhs>
decltype(std::declval<Lhs>() + std::declval<Rhs>()) sum(Lhs lhs, Rhs rhs)
{
	return lhs + rhs;
}
{% endhighlight %}

L'extrême lourdeur et la verbosité de cette syntaxe sautent aux yeux: invoquer artificiellement ``std::declval`` pour chaque paramètre simplement pour exprimer l'addition de deux types complique considérablement la signature et la rend difficile à lire.

C'est précisément cette lourdeur qui a justifié l'introduction de la syntaxe avec [*trailing return type* en C++11](https://wg21.link/N2541) (dont la motivation est détaillée dans le proposal [N1978](https://wg21.link/N1978)):

{% highlight cpp %}
template<class Lhs, class Rhs>
auto sum(Lhs lhs, Rhs rhs) -> decltype(lhs + rhs)
{
	return lhs + rhs;
}
{% endhighlight %}

Les paramètres ``lhs`` et ``rhs`` étant déjà déclarés au moment où le compilateur atteint la flèche ``->``, ils peuvent être directement utilisés dans ``decltype(lhs + rhs)``, reléguant la gymnastique de ``std::declval`` au passé.

> Depuis C++14, la **déduction automatique du type de retour** ([auto return type](#auto-as-a-return-type-depuis-c14)) permet même de **s'affranchir complètement de ``decltype``** dans ce cas simple en écrivant directement ``template<class Lhs, class Rhs> auto sum(Lhs lhs, Rhs rhs) { return lhs + rhs; }``.

### Pointeurs de fonctions et alias en syntaxe trailing

Lorsqu'on souhaite créer une fonction qui retourne un pointeur de fonction, parvenir à écrire sa déclaration en syntaxe classique est un défi en soi, et la relire l'est encore plus:

{% highlight cpp %}
int (*getFunction())(int); // Retourne un pointeur de fonction prenant un int et retournant un int
{% endhighlight %}

Il devient facile de l'écrire et de la comprendre en utilisant la syntaxe du *trailing return type*:
{% highlight cpp %}
auto getFunction() -> int (*)(int);
{% endhighlight %}

#### Alias de pointeur de fonction avec trailing return type

Le *trailing return type* ne s'applique pas uniquement aux fonctions elles-mêmes: il peut également être employé **directement dans la déclaration d'un alias de pointeur de fonction**.

Pour rappel, la formulation d'un alias de pointeur de fonction ressemble à ceci:
{% highlight cpp %}
// Avant C++11 (typedef, right-to-left):
typedef int (*LegacyFuncPtr)(float);

// Depuis C++11 (using, left-to-right):
using FuncPtr = int (*)(float);
{% endhighlight %}

Grâce au trailing return type, on peut formuler la déclaration de l'alias de pointeur de fonction lui-même avec la syntaxe fléchée:
{% highlight cpp %}
// Alias de pointeur de fonction avec trailing return type:
using FuncPtr = auto (*)(float) -> int;
{% endhighlight %}

Cette écriture offre une excellente lisibilité:
- A gauche, la signature du pointeur et ses arguments: ``auto (*)(float)``
- A droite, le type de retour produit : ``-> int``

On peut même combiner les deux syntaxes pour déclarer une fonction retournant un pointeur de fonction de façon totalement symétrique, sans avoir à subir la lecture en spirale du C:
{% highlight cpp %}
// Sans trailing return type (syntaxe historique):
int (*getFunction())(float);

// Avec trailing return type:
auto getFunction() -> auto (*)(float) -> int;
{% endhighlight %}

L'équivalent en syntaxe historique (``int (*getFunction())(float);``) est beaucoup moins clair, et impose une charge mentale importante pour simplement comprendre la ligne.

La technique consiste à lire la ligne, non pas de gauche à droite, mais en spirale 🐌 (Si si, c'est pas une blague: [*Clockwise/Spiral Rule*](https://c-faq.com/decl/spiral.anderson.html)).

On part de l'identifiant au milieu, puis on tourne dans le sens horaire:

{:refdef: class="text-center"}
![Clockwise Spiral Rule](/assets/images/articles/c++/almost_always_auto/clockwise_spiral_rule.drawio.svg)
{: refdef}

1. On part de l'identifiant au milieu : ``getFunction``
2. On regarde à droite : ``()`` &rarr; c'est une fonction
3. On regarde à gauche : ``*`` &rarr; ...qui retourne un pointeur
4. On repart à droite : ``(float)`` &rarr; ...vers une fonction prenant un ``float``
5. On revient tout à gauche : ``int`` &rarr; ...et retournant un ``int``.

Cette gymnastique d'aller-retour devient vite intenable sur des signatures plus complexes (par exemple si ``getFunction`` prend elle-même des arguments: ``int (*getFunction(char))(float);``).

> A noter que c'est aussi de cette façon que doivent procéder **les compilateurs** pour comprendre cette ligne.

Avec le *trailing return type*, cette charge mentale s'évanouit: la lecture redevient strictement linéaire de gauche à droite (**left-to-right**):
{% highlight cpp %}
auto getFunction() -> auto (*)(float) -> int;
{% endhighlight %}
``auto getFunction()`` &rarr; une fonction qui produit (``->``) un pointeur de fonction ``auto (*)(float)`` qui produit (``->``) un ``int``.

### Simplifie la résolution des scopes

Un autre avantage non négligeable du *trailing return type* est une simplification de la résolution des scopes:
{% highlight cpp %}
struct Foo
{
	using Int = std::int16_t;
	Int getNumber();
};

using Int = std::int64_t;

Int Foo::getNumber() { return 0; } // Ne compile pas, type de retour incorrect
Foo::Int Foo::getNumber() { return 0; } // Ok

auto Foo::getNumber() -> Int { return 0; } // Ok
{% endhighlight %}

Le *trailing return type* étant après le nom de la fonction, il prend en compte **le même scope** que celle-ci.<br>
Lorsqu'on utilise beaucoup de namespaces, nested classes et alias de types, le *trailing return type* permet d'avoir une syntaxe beaucoup plus simple et claire.

### Levée d'ambiguïté par le trailing return type

Lorsqu'on définit une fonction depuis le namespace global, le *trailing return type* permet même de lever une ambiguïté du compilateur:
{% highlight cpp %}
using Int = std::int64_t;

Int ::Foo::getNumber() { return 0; }
{% endhighlight %}

Clang:
{% highlight console %}
<source>:12:1: error: 'Int' (aka 'int') is not a class, namespace, or enumeration
   12 | Int ::Foo::getNumber() { return 0; }
      | ^
1 error generated.
{% endhighlight %}

MSVC:
{% highlight console %}
<source>(12): error C2825: 'Int': must be a class or namespace when followed by '::'
<source>(12): error C2510: 'Int': left of '::' must be a class/struct/union
<source>(12): error C4430: missing type specifier - int assumed. Note: C++ does not support default-int
Compiler returned: 2
{% endhighlight %}

Ici, ``Int ::Foo::getNumber`` peut être interprété par le compilateur comme étant ``Int::Foo::getNumber``.<br>
Il s'attend donc à ce que ``Int`` soit une struct, une classe, un namespace, une enum ou une union.

Cette écriture n'est plus ambiguë avec le *trailing return type*:
{% highlight cpp %}
using Int = std::int64_t;

auto ::Foo::getNumber() -> Int { return 0; }
{% endhighlight %}

### Syntaxe uniforme avec les lambdas

Cette nouvelle syntaxe apporte aussi une **uniformisation entre la syntaxe des fonctions et celle des lambdas**.

Les lambdas (C++11) s'écrivent de la façon suivante, avec le type de retour à droite:
{% highlight cpp %}
auto sum = [](int lhs, int rhs) -> int {
	return lhs + rhs;
};
{% endhighlight %}

A noter qu'ici, ``auto`` n'est pas le type de la valeur de retour de la lambda, mais le type de la lambda elle-même.<br>
Cela a été abordé dans la [section précédente](#placeholder-type-specifiers-depuis-c11).

### Cohérence avec les Deduction Guides (C++17)

Cette harmonisation visuelle et conceptuelle franchit une étape supplémentaire avec l'introduction de [**CTAD (Class Template Argument Deduction)**](https://en.cppreference.com/w/cpp/language/class_template_argument_deduction) en C++17.

Lorsqu'on définit des [**guides de déduction explicites** (*user-defined deduction guides*)](https://en.cppreference.com/w/cpp/language/class_template_argument_deduction#User-defined_deduction_guides) pour enseigner au compilateur comment déduire les paramètres de template d'une classe lors de son instanciation, la syntaxe retenue s'aligne visuellement de façon parfaite avec le *trailing return type*:

{% highlight cpp %}
template<class T>
Data(const T&) -> Data<T>;
{% endhighlight %}

Ce choix met en avant la **cohérence conceptuelle du symbole ``->``**, qui se lit uniformément à travers tout le C++ moderne comme **"produit / yields"**:
- **Fonctions**: ``auto f(Args...) -> Ret`` &rarr; la fonction appelée avec ces arguments *produit* un type de retour ``Ret``.
- **Lambdas**: ``[](Args...) -> Ret { ... }`` &rarr; la lambda appelée avec ces arguments *produit* un type de retour ``Ret``.
- **Deduction Guides**: ``Class(Args...) -> Class<T>`` &rarr; la construction à partir de ces arguments *produit / déduit* l'instanciation ``Class<T>``.

Loin d'être un artifice isolé, la syntaxe fléchée devient ainsi un connecteur sémantique universel dans le système de types: il exprime à chaque fois la transition logique entre une signature d'entrée (paramètres ou arguments de constructeur) et le type résultant en sortie.

> En résumé, utiliser ``auto`` avec le *trailing return type* permet de **simplifier et clarifier** les types retournés par les fonctions, **lever des ambiguïtés** du compilateur, **uniformiser** la manière dont les types de retour sont déclarés (en parfaite cohérence avec les lambdas et les deduction guides) et permet aux fonctions de **retourner des types dépendant des paramètres**.<br>
> Cette pratique est **recommandée en C++ moderne**.

## AAA (Almost Always Auto) (depuis C++11)

Le principe **AAA (Almost Always Auto)** a vu le jour dès le C++11 pour encourager l'utilisation d'``auto`` par défaut. Au fil des versions du standard, les raisons d'adopter cette pratique n'ont cessé de croître.

Comme nous venons de le voir, ``auto`` apporte de nombreux avantages, aussi bien pour la lisibilité et l'apport de nouvelles fonctionnalités.

Quelques avantages notables à utiliser ``auto`` :

- [**Forcer l'initialisation des variables**](#auto-force-linitialisation), évitant au développeur un oubli d'initialisation (``int i;``) et donc des erreurs
- [**Éviter les conversions implicites**](#clarifie-les-appels-effectués) lors de l'initialisation (ex: ``float f = 1;``: conversion implicite de int vers float)
- [**Réduire la verbosité**](#réduction-de-la-verbosité) pour les types longs (notamment les **itérateurs**)
- Couplé à l'[initialisation uniforme](/articles/cpp/uniform_initialization), il contribue à réduire la charge mentale causée par les multiples façons d'écrire la même chose. Le C++ devient un langage beaucoup plus lisible et abordable.
- Le type est déjà renseigné (ou déduit) à droite du signe égal, **pas de redondance** en l'écrivant aussi à gauche.
- Les **templates** deviennent beaucoup [**plus lisibles**](#abbreviated-function-template-depuis-c20) (depuis C++20)
- ``auto`` est le seul moyen de [**typer une lambda**](#typer-une-lambda)
- [**Faciliter les migrations d'API**](#faciliter-les-migrations-dapi) en protégeant le code appelant lorsque le type de retour d'une fonction évolue

Mais il reste un problème:<br>
Dans l'écriture suivante, le compilateur n'est pas tenu de considérer la ligne comme étant une **simple initialisation de variable**:
{% highlight cpp %}
auto string = std::string{"Hello World"};
{% endhighlight %}
Le compilateur peut considérer cette instruction comme étant la **création d'une valeur**, **puis son déplacement** dans la variable ``string``. Engendrant un léger surcoût.

> Il ne faut cependant pas négliger les capacités d'optimisation des compilateurs, qui la plupart du temps parviennent à supprimer le coût de ces déplacements.

Ce surcoût est généralement considéré comme négligeable, sauf dans certains cas où l'opération est coûteuse:
{% highlight cpp %}
auto array = std::array<int, 5>{1, 2, 3, 4, 5}; // Avant C++17 : peut créer un temporaire puis le copier/déplacer
{% endhighlight %}

*(Note : avant C++17, les arguments `<int, 5>` étaient obligatoires car le [CTAD (Class Template Argument Deduction)](/articles/cpp/templates#ctad-class-template-argument-deduction-depuis-c17) n'existait pas encore)*

[`std::array`](https://en.cppreference.com/w/cpp/container/array) étant un [type trivial](/articles/cpp/move_semantic#type-trivial), **son déplacement fait une copie**, représentant là aussi un surcoût.<br>
Avant C++17, on pouvait donc décider de ne pas utiliser ``auto`` pour éviter ce surcoût, en initialisant directement le tableau sans passer par un temporaire à droite du `=` :
{% highlight cpp %}
std::array<int, 5> array{1, 2, 3, 4, 5}; // Aggregate initialization directe : aucune copie
{% endhighlight %}

{% gif /assets/images/articles/c++/almost_always_auto/person-of-interest-please-stop.gif %}

Dans certains cas (avant C++17), l'écriture avec ``auto`` était même impossible. Lorsqu'un type est non-copyable ET non-movable, comme [`std::mutex`](https://en.cppreference.com/w/cpp/thread/mutex) ou [`std::lock_guard`](https://en.cppreference.com/w/cpp/thread/lock_guard), l'initialisation avec `=` exigeait l'existence d'un constructeur de copie ou de déplacement :
{% highlight cpp %}
auto m = std::mutex{}; // Ne compile pas en C++14
{% endhighlight %}
{% highlight cpp %}
std::mutex m{};
auto lock = std::lock_guard<std::mutex>{m}; // Ne compile pas en C++14
{% endhighlight %}
{% highlight cpp %}
std::mutex m{};
std::lock_guard<std::mutex> lock{m}; // Compile
{% endhighlight %}

Ceci explique le "**Almost**" dans "Almost Always Auto". On est passé à ça 🤏 d'avoir une règle d'écriture uniforme.

{% gif /assets/images/articles/c++/almost_always_auto/person-of-interest-i-believed-in-you.gif %}

Bonne nouvelle cependant : la [*guaranteed copy elision* en C++17](https://en.cppreference.com/cpp/language/copy_elision#Prvalue_semantics_%28%22guaranteed_copy_elision%22%29) **résout ces deux problèmes**. Ces écritures avec ``auto`` compilent désormais sans erreur (y compris pour ``std::mutex`` et ``std::lock_guard``) et **sans surcoût de copie** sur des types comme ``std::array``.<br>
Bien que "**Almost** Always Auto" reste pertinent sur d'anciens standards, la transition vers [**Always Auto**](#aa-always-auto-depuis-c17) s'est imposée grâce aux optimisations introduites en C++17.

Certains développeurs préfèrent utiliser ``auto`` **avec parcimonie**, principalement en **remplacement de types particulièrement verbeux** (notamment les **itérateurs**), lorsque le **type est déjà explicitement visible à droite** et/ou que son utilisation rend le code **plus lisible**. C'est notamment la position du [**Google C++ Style Guide**](https://google.github.io/styleguide/cppguide.html#auto) et des [**LLVM Coding Standards**](https://llvm.org/docs/CodingStandards.html#use-auto-type-deduction-to-make-code-more-readable), qui **rejettent explicitement l'approche _Almost Always Auto_**, ou plus modérément des [**C++ Core Guidelines (ES.11)**](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es11-use-auto-to-avoid-redundant-repetition-of-type-names) qui proposent d'utiliser *auto* pour éviter la redondance sans recommander explicitement l'[*Always Auto*](#aa-always-auto-depuis-c17).

Dans le même esprit, certains évitent ``auto`` à cause de noms de fonctions et de variables **pas assez explicites** sur le type qu'elles contiennent ou retournent : pour eux, le type de retour renseigné explicitement participe à la compréhension de ce que fait la fonction (c'est l'argument principal que j'entends). Pour ma part, je recommande plutôt de rendre les noms de variables et fonctions plus explicites.<br>
Ceci est très courant, notamment dans un cadre professionnel où plusieurs développeurs collaborent sur le même projet.<br>
Dans ce contexte, les outils modernes comme les IDE qui **affichent les types au survol** peuvent atténuer les inconvénients d'une généralisation de ``auto``.<br>
Je voudrais aussi souligner [cet avantage](#faciliter-les-migrations-dapi) à généraliser l'utilisation de ``auto``.

D'autres développeurs vont encore plus loin et sont tentés de **ne jamais utiliser ``auto``**, par crainte de perdre leur maîtrise sur leur typage. Ce choix strict fait toutefois passer à côté de tous les autres avantages qu'apporte ``auto`` (initialisation forcée, absence de conversions implicites silencieuses, généricité, etc).

Et à l'opposé, d'autres prônent l'utilisation **quasi systématique** de ``auto``, comme Scott Meyers ([*Effective Modern C++*, conseils 5 et 6](https://www.amazon.fr/Effective-Modern-C-Scott-Meyers/dp/1491903996)) et [Herb Sutter (GotW #94)](https://herbsutter.com/2013/08/12/gotw-94-solution-aaa-style-almost-always-auto/).

> De par mes expériences personnelles en contexte professionnel, ce que je constate sur les projets historiques est un **refus catégorique d'``auto``**, suivi de **réunions/présentations/échanges** sur les avantages à l'adopter, d'abord dans **certaines situations** [pour la lisibilité](#réduction-de-la-verbosité) puis dans des **cas plus spécifiques** (comme les **templates** [¹](#auto-couplé-aux-templates) [²](#abbreviated-function-template-depuis-c20)), **se généralisant progressivement** à d'autres usages pour diverses raisons citées dans cet article.
>
> Les équipes attendent souvent que ce genre de changement soit décidé comme devant être **directement généralisé** à tout le projet, mais je constate que cette adoption se fait **au rythme de la prise de confiance et d'habitude des développeurs**, chacun à son rythme, sans que ce soit forcé ou proscrit de manière bien tranchée.
>
> Pour les projets de groupe (non *open source*) qui décident de passer à un usage d'``auto`` avec parcimonie, je trouve personnellement plus sain de ne pas figer de règle stricte sur l'usage ou non d'``auto`` dans chaque situation. Tant que les développeurs s'accordent plus ou moins sur une philosophie *Almost Always Auto*.
>
> La rédaction de cet article est d'ailleurs en majorité motivée par mon intention de **fournir toutes les billes décisionnaires** nécessaires à quiconque voudrait se positionner dans son niveau d'adoption de ce mot-clé, tout en connaissant [les pièges](#oublier-une-conversion-explicite) dans chaque situation.
{: #retour-experience-auto}

## ``auto`` as a return type (depuis C++14)

A partir de C++14, on peut **laisser le compilateur déduire le type de retour** d'une fonction à partir des ``return`` qui la composent:

{% highlight cpp highlight_lines="2" %}
template<class Lhs, class Rhs>
auto sum(Lhs lhs, Rhs rhs)
{
	return lhs + rhs;
}
{% endhighlight %}

Cependant, ce n'est pas une écriture que vous verrez souvent car elle **comporte des risques** et qu'elle **ne couvre pas toutes les situations**.

Retourner ``auto`` peut être suffisant **dans les définitions** car le compilateur a accès aux ``return`` pour déduire le type à retourner.<br>
Mais **pas dans les déclarations** car le compilateur n'a **pas accès au corps de la fonction** pour déduire le type de retour (par exemple lorsqu'on importe les headers d'une bibliothèque sans en avoir les sources).

Dans  l'exemple suivant, un **``auto`` as a return type** est utilisé dans ``Sum.cpp``, mais pas dans ``Sum.h``.<br>
Dans ``Sum.h`` on utilise un [**Trailing return type**](#trailing-return-type-depuis-c11) pour **renseigner explicitement le type de retour**.

Sum.h
{% highlight cpp highlight_lines="2" %}
template<class Lhs, class Rhs>
auto sum(Lhs lhs, Rhs rhs) -> decltype(lhs + rhs);
{% endhighlight %}

Sum.cpp
{% highlight cpp %}
template<class Lhs, class Rhs>
auto sum(Lhs lhs, Rhs rhs)
{
	return lhs + rhs;
}
{% endhighlight %}

Il arrive que la fonction contienne plusieurs ``return``.

Contrairement aux ternaires, sur lesquelles [``auto`` déduit automatiquement le type commun](#common-type-deduction), ``auto`` comme type de retour **exige que toutes les valeurs retournées partagent exactement le même type**.

{% highlight cpp %}
auto getText(int value)
{
	if (value >= 0)
		return "La valeur est positive"; // const char*
	else
		return std::string_view{"La valeur est négative"}; // std::string_view
}
{% endhighlight %}

Ceci provoque une erreur de compilation, bien qu'un [type commun](/articles/cpp/type_traits#type_commun) existe (``std::string_view``)

> \<source\>:9:29: **error**: inconsistent deduction for auto return type: 'const char*' and then 'std::basic_string_view<char>'

L'ambiguïté peut être résolue en précisant explicitement le type:

{% highlight cpp %}
auto getText(int value) -> std::string_view
{
	if (value >= 0)
		return "La valeur est positive"; // const char*
	else
		return std::string_view{"La valeur est négative"}; // std::string_view
}
{% endhighlight %}

Le compilateur tente maintenant de construire un ``std::string_view`` à partir du ``const char*`` retourné. Ce qui est fait via un appel implicite à un constructeur de ``std::string_view``.

> Attention toutefois: **Evitez les conversions implicites** autant que possible, c'est une mauvaise pratique. Le code précédemment n'est là qu'a des fins de démonstration pour montrer les problèmes que l'on peut rencontrer avec le *auto as a return type*
{: .block-warning }

Notez qu'il est possible de retourner ``auto`` en suivant le *trailing return type* pour respecter l'uniformisation:

{% highlight cpp %}
template<class Lhs, class Rhs>
auto sum(Lhs lhs, Rhs rhs) -> auto
{
	return lhs + rhs;
}
{% endhighlight %}

Ici, il n'y a pas de redondance du mot clef ``auto``.<br>
**Seul celui à droite désigne le type de retour** de la fonction.<br>
Celui de gauche est simplement nécessaire pour l'écriture du *trailing return type*.

> Ici, il n'y a aucun intérêt autre que l'uniformisation d'écrire ``-> auto``.<br>
> Ecrire simplement ``auto sum(Lhs lhs, Rhs rhs)`` revient au même.

### Déduction récursive

Il est possible d'utiliser la déduction du type de retour pour des fonctions récursives. Cependant, le compilateur doit rencontrer au moins un ``return`` fournissant un type concret **avant** l'appel récursif pour pouvoir déduire le type.

{% row %}
{% highlight cpp %}
// Ok: le premier return donne le type
auto factorial(int n) 
{
    if (n <= 1) return 1; // int
    return n * factorial(n - 1);
}
{% endhighlight %}

{% highlight cpp %}
// Erreur: type inconnu lors de l'appel
auto factorial(int n) 
{
    if (n > 1) 
        return n * factorial(n - 1);
    return 1;
}
{% endhighlight %}
{% endrow %}

## ``decltype(auto)`` (depuis C++14)

``decltype(auto)`` se comporte exactement comme un ``decltype(expr)`` dans lequel ``expr`` est l'expression d'initialisation (ou l'expression de retour pour une fonction). Contrairement à ``auto`` ([**Placeholder type specifiers**](#placeholder-type-specifiers-depuis-c11)), il permet de **préserver les propriétés cvref** (``const``/``volatile``/``reference``).

> Écrire ``decltype(auto) x = expr;`` est rigoureusement équivalent à écrire ``decltype(expr) x = expr;``.

``decltype(auto)`` est particulièrement utile lorsqu'il est nécessaire de préserver la nature exacte de l'expression retournée, que ce soit une référence ou un type constant:

{% highlight cpp linenos highlight_lines="5" %}
int foo();
int& bar();

template<class Function>
auto call(Function function) -> decltype(auto)
{
	return function();
}

// call(foo) retourne un int
// call(bar) retourne un int&
{% endhighlight %}

``decltype(auto)`` est aussi utilisable pour initialiser une variable en conservant les propriétés cvref de la valeur assignée:
{% highlight cpp linenos highlight_lines="3" %}
auto main() -> int
{
	decltype(auto) result = call(bar);
	return result;
}
{% endhighlight %}

Avec cette initialisation de variable, il est possible de faire ceci:

{% highlight cpp %}
auto i = 10; // int
decltype(auto) j = i; // int
decltype(auto) k = (i); // int&
{% endhighlight %}

L'utilisation de **parenthèses** autour de ``i`` **force la déduction en référence**.<br>
Sans les parenthèses, le résultat est une copie.

Il en va de même pour le retour d'une fonction:

{% highlight cpp %}
decltype(auto) getValue() { return m_value; } // Retourne une copie (T)
decltype(auto) getReference() { return (m_value); } // Retourne une référence (T&)
{% endhighlight %}

## Forwarding Reference (``auto&&``) (depuis C++11)

Le terme "**forwarding reference**" (autrefois appelé *universal reference*) a été inventé par **Scott Meyers** pour désigner une référence qui peut se lier aussi bien à des [**lvalues**](/articles/cpp/value_categories#lvalue) qu'à des [**rvalues**](/articles/cpp/value_categories#rvalue), tout en préservant leur nature (const, rvalue, etc.).

Dans un contexte de template:
- ``T&&`` est une **forwarding reference** (ou ``auto&&`` dans une [**abbreviated function template**](#abbreviated-function-template-depuis-c20)).
- ``T&&`` hors template (ex: ``void f(int&&)``) est une **rvalue reference**.

Le mot-clef ``auto&&`` est **toujours une forwarding reference**, car ``auto`` est déduit selon les mêmes règles qu'un paramètre de template. C'est l'outil idéal pour manipuler des objets de manière générique sans savoir à l'avance s'il s'agit d'une [**lvalue**](/articles/cpp/value_categories#lvalue) ou d'une [**rvalue**](/articles/cpp/value_categories#rvalue).

{% highlight cpp %}
// auto&& sera une lvalue ou rvalue reference selon la valeur reçue:
auto&& variable = getValue(); // Placeholder type specifier (C++11)
auto lambda = [](auto&& x) {}; // Paramètre template de lambda (C++14)
void function(auto&& x); // Paramètre template de fonction (C++20)
{% endhighlight %}

## ``decltype(auto)`` (C++14) vs ``auto&&`` (C++11) en type de retour

Lorsqu'il s'agit de retourner une valeur ou une référence de manière générique (notamment pour des accesseurs), deux approches aux philosophies différentes coexistent:

- **``decltype(auto)`` est plus rigide**: il déduit le type exact de l'expression. Il nécessite des parenthèses autour du membre retourné (ex: ``return (m_value);``) pour retourner une référence et ne pas faire de **copie par accident**.
- **``auto&&`` est plus flexible**: il se comporte comme une *forwarding reference* et déduit une référence si l'expression en est une (même sans parenthèses), ce qui en fait le compagnon idéal du [**Deducing This (C++23)**](/articles/cpp/objects#deducing-this) pour les accesseurs génériques:

{% highlight cpp %}
decltype(auto) get(this auto&& self) { return (self.m_value); }
// ou:
auto&& get(this auto&& self) { return self.m_value; }
{% endhighlight %}

Si ``self`` est const, retourne ``const T&``. Sinon retourne ``T&``.

## Structured binding declaration (depuis C++17)

Les *[structured binding declaration](https://en.cppreference.com/cpp/language/structured_binding)* ([proposal](https://wg21.link/P1061R10)) permettent de décomposer des objets en plusieurs variables individuelles.

Cette fonctionnalité est compatible avec:
- Les *C-like array* (tableaux de taille fixe)
- Les [tuple-like](/articles/cpp/std_tuple#tuple-like) (``std::array``, ``std::tuple``, ``std::pair``)
- Les classes/structures ayant toutes leurs variables membres publiques

Leur écriture est conçue comme une variante des déclarations de variables.
En renseignant plusieurs noms de variables au lieu d'un seul.

{% highlight cpp %}
auto [x, y, z] = container;
{% endhighlight %}

### C-like array

{% highlight cpp linenos highlight_lines="6" %}
auto main() -> int
{
	int position[2];
	position[0] = 10;
	position[1] = 15;
	auto [x, y] = position;
	std::println("{} {}", x, y); // Affiche "10 15"
}
{% endhighlight %}

> Notez que **les C-like array** sont **à éviter en C++**. Préférez l'utilisation de [``std::array``](#stdarray).

### ``std::array``

{% highlight cpp linenos highlight_lines="4" %}
auto main() -> int
{
	auto position = std::array<int>{10, 15};
	auto [x, y] = position;
	std::println("{} {}", x, y); // Affiche "10 15"
}
{% endhighlight %}

### ``std::tuple``

{% highlight cpp highlight_lines="3" %}
using namespace std::literals;
auto pair = std::tuple{1, 2.2, "text"sv};
auto [integer, decimal, string] = pair;
std::println("{} {} {}", integer, decimal, string);
{% endhighlight %}

> Ce n'est pas parce qu'il y a écrit ``auto`` devant une *structured binding declaration* que les variables partagent le même type. **Chaque variable peut avoir un type différent**.<br>
> Ici, **``auto`` [ne désigne pas le type des variables déstructurées](#sous-le-capot)**.

### ``std::pair``
{% highlight cpp highlight_lines="2" %}
auto pair = std::pair{1, 2};
auto [x, y] = pair;
std::println("{} {}", x, y); // Affiche "1 2"
{% endhighlight %}

Grâce à ``std::pair`` il est possible d'obtenir les clefs et valeurs dans une *range-based for loop* sur une ``std::map``/``std::unordered_map``.

{% highlight cpp highlight_lines="5" %}
using namespace std::literals;
auto map = std::unordered_map{
	std::pair{ "key1"sv, "value1"sv }
};
for (const auto& [key, value] : map)
	std::println("{} {}", key, value); // Affiche "key1 value1"
{% endhighlight %}

> Cette utilisation au sein d'un **range-based for loop**, pour séparer clef et valeur, est **l'un des principaux cas d'utilisation** des *structured binding declaration*.

### Classes/Structures

Les classes/structures ayant **toutes leurs variables membres publiques** sont déstructurables avec une *structured binding declaration*:

{% highlight cpp linenos highlight_lines="10" %}
struct Point2d
{
	int x;
	int y;
};

auto main() -> int
{
	auto position = Point2d{10, 15}; // Construction d'un Point2d avec x valant 10 et y vallant 15
	auto [x, y] = position; // Extraction des variables membres de Point2d
	std::println("{} {}", x, y); // Affiche: "10 15"
}
{% endhighlight %}

La déstructuration doit **respecter l'ordre des paramètres**.<br>
**Leur nom n'a pas d'importance**, il peut être changé. Par exemple: ``auto [foo, bar] = position;``

{% highlight cpp linenos highlight_lines="10" %}
struct Point2d
{
	int x;
	int y;
};

auto main() -> int
{
	auto position = Point2d{10, 15};
	auto [a, b] = position;
	std::println("{} {}", a, b); // Affiche: "10 15" malgré l'utilisation de noms de variables différents
}
{% endhighlight %}

**Le nombre de variables** issues de la décomposition doit être **strictement égal** au **nombre de valeurs déstructurables**. Et ce, quel que soit le type du conteneur.<br>
Ceci est également valable pour [chaque type cité ci-dessous](#c-like-array)

{% highlight cpp %}
auto position = Point2d{10, 15};
auto [x] = position; // error: type 'Point2d' decomposes into 2 elements, but only 1 name was provided
auto [x, y] = position; // Ok
auto [x, y, z] = position; // error: type 'Point2d' decomposes into 2 elements, but 3 names were provided
{% endhighlight %}

### Propriétés cvref

Les *structured binding declarations* supportent les propriétés *cvref*, permettant d'éviter des copies inutiles ou de modifier les données contenues dans le conteneur:

{% highlight cpp linenos highlight_lines="13" %}
struct Person
{
	std::string name;
	unsigned int age;
};

auto main() -> int
{
	auto person = Person{"John Smith", 42};

	{
		auto& [name, age] = person; // name et age sont récupérés par références non constantes
		++age;
	}
	
	{
		const auto& [name, age] = person; // name et age sont récupérés par références constantes
		std::println("{} a {} ans", name, age); // Affiche "John Smith a 43 ans"
	}
}
{% endhighlight %}

Pour mieux comprendre ces mécanismes, regardons comment ça fonctionne sous le capot.

### Sous le capot

En C++, ``auto`` fait partie des éléments du langage qui ne sont que du **sucre syntaxique**, c'est à dire une écriture concise qui se déploie en un code plus complexe et verbeux.<br>
C'est à la compilation que le compilateur va "remplacer" les ``auto`` par un code plus verbeux.

Pour les cas d'usage simples, ``auto`` est simplement "remplacé" par le type déduit:
{% row %}
{% highlight cpp %}
auto i = 42;
{% endhighlight %}
{% highlight cpp  %}
int i = 42; // Résolution du type auto à la compilation
{% endhighlight %}
{% endrow %}

> En réalité, dans cet exemple simple on dit que [**le type est inféré**](https://fr.wikipedia.org/wiki/Inférence_de_types). Ici il ne s'agit pas réellement d'un remplacement de code, mais ça aboutit au même résultat.

Pour les cas un peu plus complexes comme les *structured binding declaration*, ``auto`` est remplacé par un code légèrement plus complexe:
{% highlight cpp %}
int array[2] = {1, 2};
auto [x, y] = array;
{% endhighlight %}

Equivalent produit par le compilateur:
{% highlight cpp %}
int array[2] = {1, 2};
int __array7[2] = {array[0], array[1]};
int & x = __array7[0];
int & y = __array7[1];
{% endhighlight %}

Ici, ``__array7`` est une variable créée par le compilateur à des fins de décomposition, elle aurait pu avoir n'importe quel nom tant qu'elle commence par ``__``.<br>
Les noms commençant par ``__`` sont strictement réservés aux besoins internes du compilateur, pour ce genre de cas.<br>

C'est le type de cette variable ``__array7`` qu'on a défini en écrivant ``auto`` devant la *structured binding declaration*.

{% highlight cpp %}
int i = 1;
int j = 2;
auto& [x, y] = std::make_tuple<int&, int&>(i, j); // error: non-const lvalue reference to type 'tuple<...>' cannot bind to a temporary of type 'tuple<...>'
{% endhighlight %}

``std::make_tuple`` retourne un objet temporaire, qui ne peut pas être affecté à une *lvalue reference* non constante.

Autre exemple avec ``const auto&``:
{% highlight cpp %}
int array[2] = {1, 2};
const auto& [x, y] = array;
{% endhighlight %}

Equivalent produit par le compilateur:
{% highlight cpp %}
int array[2] = {1, 2};
const int (&__array7)[2] = array;
const int & x = __array7[0];
const int & y = __array7[1];
{% endhighlight %}

Les propriétés cvref sont appliquées à ``__array7`` et répercutées sur ``x`` et ``y``.

Testons maintenant avec un *[tuple-like](/articles/cpp/std_tuple#tuple-like)*:

{% highlight cpp %}
auto p = std::pair{1, 2};
auto [x, y] = p;
{% endhighlight %}

Equivalent produit par le compilateur:
{% highlight cpp %}
std::pair<int, int> p = std::pair<int, int>{1, 2};
std::pair<int, int> __p7 = std::pair<int, int>(p);
int && x = std::get<0UL>(static_cast<std::pair<int, int> &&>(__p7));
int && y = std::get<1UL>(static_cast<std::pair<int, int> &&>(__p7));
{% endhighlight %}

On remarque que lorsqu'on utilise une déstructuration sur un [tuple-like](/articles/cpp/std_tuple#tuple-like), le compilateur transforme implicitement le code en appels à [``std::get``](https://en.cppreference.com/cpp/utility/tuple/get).

Pour les classes/structures n'ayant que des variables membres publiques, la déstructuration n'appelle pas ``std::get``. Le compilateur génère un accès direct aux membres dans l'ordre de leur déclaration.

> Vous pouvez faire vos propres analyses de transpilation de codes C++ sur l'outil en ligne [CppInsights](https://cppinsights.io/).

### Variables membres privées

[Pour rappel](#structured-binding-declaration-depuis-c17), les types compatibles avec les *structured binding declaration* sont:
- Les *C-like array* (tableaux de taille fixe)
- Les [tuple-like](/articles/cpp/std_tuple#tuple-like) (``std::array``, ``std::tuple``, ``std::pair``)
- Les classes/structures ayant toutes leurs variables membres publiques

Si une classe/structure contient des variables membres privées, il n'est pas possible de les ignorer dans une *structured binding declaration*.

{% highlight cpp linenos %}
struct Person
{
	Person(std::string firstName, std::string lastName, int birthYear):
		firstName{std::move(firstName)},
		lastName{std::move(lastName)},
		birthYear{birthYear}
	{}

	std::string firstName;
	std::string lastName;
private:
	std::size_t age = 3;
};

auto main() -> int
{
	auto person = Person{};
	auto [firstName, lastName] = person; // error: type 'Person' decomposes into 3 elements, but only 2 names were provided
	auto [firstName, lastName, age] = person; // error: cannot decompose private member 'age' of 'Person'
}
{% endhighlight %}

Cette structure ``Person`` **ne répond plus aux exigences pour être déstructurable** (qui est "**avoir toutes ses variables membres publiques**").<br>
Mais il est possible de **transformer cette structure** pour qu'elle puisse **satisfaire les critères d'un [tuple-like](/articles/cpp/std_tuple#tuple-like)**.<br>
Elle en deviendrait déstructurable.

Pour cela il faut la rendre compatible avec [``std::get``](https://en.cppreference.com/cpp/utility/tuple/get).
Ce qui implique d'ajouter:
- Une spécialisation de ``std::tuple_size``
- Une spécialisation de ``std::tuple_element``

{% highlight cpp linenos highlight_lines="42" %}
struct Person
{
	Person(std::string firstName, std::string lastName, int birthYear):
		firstName{std::move(firstName)},
		lastName{std::move(lastName)},
		birthYear{birthYear}
	{}

	// Fonction membre pour accéder aux variables membres depuis la spécialisation de std::tuple_element<I, Person>
	template<std::size_t I, class T>
	constexpr auto&& get(this T&& self) noexcept
	{
		if constexpr (I == 0)
			return std::forward<T>(self).firstName;
		else if constexpr (I == 1)
			return std::forward<T>(self).lastName;
		else if constexpr (I == 2)
			return std::forward<T>(self).birthYear;
	}

    std::string firstName;
	std::string lastName;
private:
	int birthYear;
};

// Spécialisation de std::tuple_size pour le type Person. Pour préciser qu'il contient 3 éléments.
template<>
struct std::tuple_size<Person>: std::integral_constant<std::size_t, 3>
{};

// Spécialisation de std::tuple_element pour le type Person. Pour accéder aux éléments.
template<std::size_t I>
struct std::tuple_element<I, Person>
{
    using type = std::remove_cvref_t<decltype(std::declval<Person>().get<I>())>;
};

auto main() -> int
{
	auto person = Person{"Bjarne", "Stroustrup", 1950};
	const auto& [firstName, lastName, birthYear] = person;
	std::println("{} {} est né en {}", firstName, lastName, birthYear);
}
{% endhighlight %}

Si la classe/structure contenait d'autres variables publiques ou privées, elles ne seraient pas récupérables avec la *structured binding declaration* tant qu'elles ne sont pas supportées par ces éléments que nous venons d'ajouter.

> A noter que c'est exactement par ce procédé, avec une implémentation personnalisée de ``std::tuple_size`` et de ``std::tuple_element``, que le support des *structured binding declaration* a été ajouté sur les types ``std::array`` ([ici](https://en.cppreference.com/cpp/container/array#Helper_classes)), ``std::pair`` ([ici](https://en.cppreference.com/cpp/utility/pair#Helper_classes)) et évidemment ``std::tuple`` ([ici](https://en.cppreference.com/cpp/utility/tuple#Helper_classes)).

### constexpr Structured Binding (depuis C++26)

Avant C++26, les *structured binding declaration* ne peuvent pas être constexpr:
{% highlight cpp %}
constexpr auto [x, y] = std::pair{1, 2}; // error: structured binding declaration cannot be 'constexpr'
{% endhighlight %}

Depuis C++26 ([proposal](https://wg21.link/p2686r5), [approval](https://wg21.link/P2686r5/status)), les *structured binding declaration* supportent constexpr.<br>
Ce n'est cependant [pas encore supporté par les compilateurs](https://en.cppreference.com/cpp/26) à l'heure où j'écris.

### Attributs individuels (depuis C++26)

Les *structured binding declaration* ne supportent pas les [attributs](/articles/cpp/attributes) individuels avant C++26:
{% highlight cpp %}
int i = 0, j [[maybe_unused]] = 0; // Ok, individual attributes
auto [k, l [[maybe_unused]] ] = std::pair{1, 2}; // warning: an attribute specifier sequence attached to a structured binding declaration is a C++2c extension [-Wc++26-extensions]
[[maybe_unused]] auto [x, y] = std::pair{1, 2}; // Ok
{% endhighlight %}

A noter que le compilateur se plaint d'une variable non utilisée seulement lorsque toutes les variables d'un *structured binding declaration* sont inutilisées.
{% highlight cpp %}
auto [x, y] = std::pair{1, 2}; // warning: unused variable '[x, y]' [-Wunused-variable]
{% endhighlight %}
Si on utilise au moins une des variables, la *structured binding declaration* devient pertinente pour extraire la ou les valeurs utiles, donc cet avertissement disparaît.
{% highlight cpp %}
auto [x, y] = std::pair{1, 2}; // Ok
auto n = x; // warning: unused variable 'n' [-Wunused-variable]
{% endhighlight %}

### Structured binding declaration as a condition (depuis C++26)

Avant C++26, les *structured binding declaration* ne sont pas autorisées dans les conditions:
{% highlight cpp %}
if (auto [x, y] = std::pair{1, 2}) {} // warning: ISO C++17 does not permit structured binding declaration in a condition [-Wbinding-in-condition]
{% endhighlight %}

Il est cependant possible de les utiliser dans la partie initialisation des conditions ([init-statement (C++17)](/articles/cpp/control_flow#init-statement-depuis-c17)), dans laquelle elles se comportent comme n'importe quelle déclaration écrite à cet endroit:
{% highlight cpp %}
if (auto [x, y] = std::pair{1, 2}; x == y) {} // Ok
{% endhighlight %}

Depuis C++26, il est possible d'écrire directement une *structured binding declaration* dans la partie conditionnelle  ([proposal](https://wg21.link/p0963r3), [approval](https://wg21.link/p0963r3/status)), apportant une nouvelle mécanique que nous allons détailler.

{% highlight cpp %}
if (auto [x, y] = std::pair{1, 2}) {} // Ok depuis C++26
{% endhighlight %}

Cette écriture n'est pas sans rappeler les [*range-based for loop*](/articles/cpp/control_flow#range-based-for-loop-depuis-c11) dans lesquelles il est également possible d'utiliser une *structured binding declaration* pour décomposer l'objet pointé par l'iterateur.

{% highlight cpp %}
for (auto [x, y] : container) {}
{% endhighlight %}

C'est dans cette optique qu'a été proposé le port des *structured binding declaration* aux conditions.

Dans une *range-based for loop*, **la condition n'évalue pas les variables issues de la décomposition, mais l'itérateur**. Ainsi, la boucle se poursuit **jusqu'à atteindre la [valeur sentinelle](https://fr.wikipedia.org/wiki/Valeur_sentinelle)** signalant la fin des éléments itérables.

La *structured binding declaration* dans une condition fait une vérification un peu similaire sur l'objet.
La condition **caste l'objet en bool** pour vérifier la validité de la condition, **puis décompose ses éléments**.

{% highlight cpp linenos highlight_lines="6 15" %}
struct Stock
{
	unsigned int available;
	unsigned int reserved;

	explicit operator bool() const noexcept
	{
		return available >= reserved;
	}
};

auto main() -> int
{
	auto stock = Stock{10, 3};
	if (auto [available, reserved] = stock)
		std::println("Articles prêts pour livraison: {}\nStock total: {}", reserved, available);
	else
		std::puts("Stock insuffisant!");
}
{% endhighlight %}

{% highlight console %}
Articles prêts pour livraison: 3
Stock total: 10
{% endhighlight %}

> Attention, contrairement aux *range-based for loop* qui utilisent le caractère ``:`` comme **séparateur entre élément et conteneur** (symbolisant l'opération d'itération), une *structured binding declaration* dans une condition est bien une **déclaration complète**, sans séparateur. C'est pourquoi on y trouve un ``=`` et non un ``:``.<br>
> ``for (auto [x, y] : container)`` (pas de ``=``)<br>
> ``if (auto [x, y] = std::pair{1, 2})`` (pas de ``:``)
{: .block-warning }

Certains types standards supportent leur utilisation au sein d'une *structured binding declaration* dans une condition, nous allons en voir quelques uns.

#### Structured binding declaration: ``std::from_chars`` / ``std::to_chars``

La fonction ``std::to_chars``, permettant d'**écrire un nombre dans une chaîne de caractères**, retourne une structure ``std::to_chars_result`` informant l'appelant du bon déroulé de cette écriture.<br>
Cette structure contient 2 variables membres publiques **pouvant être décomposées** par une *structured binding declaration*:

| Member name | Définition |
| ``ptr`` | a pointer of type ``char*`` (public) |
| ``ec`` | an error code of type [``std::errc``](https://en.cppreference.com/cpp/error/errc) (public) |

([Source: CppReference ``std::to_chars_result``](https://en.cppreference.com/cpp/utility/to_chars_result#Data_members))

Cette structure a la particularité d'avoir un [``operator bool()``](https://en.cppreference.com/cpp/utility/to_chars_result#operator_bool) en C++26, lui permettant d'être **utilisable dans une condition**.<br>
Cet opérateur vérifie que sa variable membre publique ``ec`` (error code) ne contient aucun code d'erreur (``std::errc{}``).

Avant C++26, on utilise l'écriture:
{% highlight cpp linenos highlight_lines="3 4" %}
auto string = std::string{};
string.resize(20);
if (auto [pointer, errorCode] = std::to_chars(std::data(string), std::data(string) + std::size(string), 3.14);
	errorCode == std::errc{})
	std::println("{}", string);
else
{
	// Gestion d'erreur
}
{% endhighlight %}
([Pour la gestion d'erreur](https://en.cppreference.com/cpp/error/errc#Example))

> Dans le code précédent, remarquez l'utilisation de l'[*init-statement*](/articles/cpp/control_flow#init-statement-depuis-c17) dans la condition pour restreindre la portée des variables ``pointer`` et ``errorCode`` au scope de cette condition.

Depuis C++26, on peut écrire:
{% highlight cpp linenos highlight_lines="3" %}
auto string = std::string{};
string.resize(20);
if (auto [pointer, errorCode] = std::to_chars(std::data(string), std::data(string) + std::size(string), 3.14))
	std::println("{}", string);
else
{
	// Gestion d'erreur
}
{% endhighlight %}

> La même chose pourrait être dite au sujet de la fonction [``std::from_chars``](https://en.cppreference.com/cpp/utility/from_chars), qui sert à **parser un nombre** dans une chaîne de caractères.

## ``auto`` in template parameters (depuis C++17)

> Si vous n'êtes pas familiers avec les templates, passez faire un tour [ici](/articles/cpp/templates).

Vous avez sûrement remarqué que certains templates prennent des valeurs, au lieu de prendre des types.

Par exemple:
{% highlight cpp %}
auto array = std::array<int, 3>{ 1, 2, 3 };
{% endhighlight %}

Ici, on instancie un ``std::array`` contenant 3 éléments de type ``int``. Le nombre d'éléments est renseigné en template.

Le passage de valeur en template est possible en écrivant le type accepté à la place de ``typename``/``class`` dans la template (``template<std::size_t>``):

{% highlight cpp %}
template<std::size_t value>
constexpr auto constant = value;
constexpr auto IntConstant42 = constant<42>;
{% endhighlight %}

Pour plus de généricité, il est également possible de le définir avec ``auto`` (``template<auto>``).
Ici, ``auto`` sert à indiquer une valeur en template qui sera déduite à l'instanciation.

{% highlight cpp %}
template<auto value>
constexpr auto constant = value;
constexpr auto IntConstant42 = constant<42>;
{% endhighlight %}

Equivaut à:

{% highlight cpp %}
template<class Type, Type value>
constexpr Type constant = value;
constexpr auto IntConstant42 = constant<int, 42>;
{% endhighlight %}

``template<auto>`` accepte toute *constant expression*, c'est à dire toute valeur connue à la compilation (integral, pointer, pointer to member, enum, lambda, constexpr object).

> ``template<auto>`` ne supporte pas le type ``double`` avant C++20.
{: .block-warning }

Utilisé dans une variadic, chaque valeur passée en template peut avoir son propre type:

{% highlight cpp %}
template<auto... vs>
struct HeterogenousValueList {};
using MyList = HeterogenousValueList<42, 'X', 13u>;
{% endhighlight %}

### ``auto`` in lambda template parameters (depuis C++20)

Avec le support des templates sur les lambdas en C++20, il est possible d'utiliser ``auto`` en type templaté.

{% highlight cpp linenos highlight_lines="1 8 9" %}
auto apply = []<auto Operation>(int lhs, int rhs) {
	return Operation(lhs, rhs);
};

auto add = [](int lhs, int rhs) { return lhs + rhs; };
auto multiply = [](int lhs, int rhs) { return lhs * rhs; };

std::println("3 + 4 = {}", apply.operator()<add>(3, 4)); // 7
std::println("3 * 4 = {}", apply.operator()<multiply>(3, 4)); // 12
{% endhighlight %}

## AA (Always Auto) (depuis C++17)

En C++17, le langage garantit la [copy elision](/articles/cpp/copy_elision), faisant disparaitre les surcoûts que nous avons vus [à la fin de la partie sur "Almost Always Auto"](#aaa-almost-always-auto-avant-c17), rendant l'utilisation de ``auto`` possible même sur des types qui ne sont ni copyables, ni movables.

La [copy elision](/articles/cpp/copy_elision) est une optimisation qui élimine la création et la copie d'objets temporaires ([prvalue](/articles/cpp/value_categories#prvalue)). Au lieu de créer une copie intermédiaire, l'objet est directement construit à l'emplacement final.

Suite à ce changement dans le langage ([*guaranteed copy elision* en C++17](https://en.cppreference.com/cpp/language/copy_elision#Prvalue_semantics_%28%22guaranteed_copy_elision%22%29)), la principale restriction technique qui motivait le *« Almost »* dans le [GotW #94 d'Herb Sutter](https://herbsutter.com/2013/08/12/gotw-94-solution-aaa-style-almost-always-auto/) (l'impossibilité d'utiliser ``auto`` pour les types non-déplaçables comme ``std::mutex`` ou le surcoût sur les types triviaux) disparaît, permettant de passer d'un style **AAA** (*Almost Always Auto*) à **AA** (*Always Auto*).

A votre tour de prendre le pas et d'adopter ``auto`` dans vos projets! 🥳

{% gif /assets/images/articles/c++/almost_always_auto/person-of-interest-fusco.gif %}

### Résumé des bonnes pratiques

- Privilégiez **``const auto&``** par défaut pour les objets complexes pour éviter les copies.
- Utilisez **``auto*``** pour rendre explicite le fait que vous travaillez avec des pointeurs.
- Ne voyez pas ``auto`` comme un joker, mais comme un moyen de **rendre les conversions explicites**.
- Utilisez ``auto`` pour [**protéger votre code lors des migrations d'API**](#faciliter-les-migrations-dapi) (en évitant de figer les types de retour) et pour [**propager les types de bout en bout**](#propagation-complete-des-types) (paramètres + retour) : cela facilite aussi bien l'évolution de vos propres fonctions que les montées de version de vos dépendances.

> À noter que l'utilisation de ``auto`` est **interdite pour les variables membres non-statiques** d'une classe ou structure. Celles-ci doivent avoir un type explicite car le compilateur doit connaître la taille et le layout de la classe au moment de sa définition.

{% highlight cpp %}
struct Point {
    auto x = 0; // Erreur: auto interdit ici
    auto y = 0.0; // Erreur
};
{% endhighlight %}

{% highlight cpp %}
struct Point {
    int x = 0; // Ok
    double y = 0.0; // Ok
    static constexpr auto Z = 42; // Ok (statique)
};
{% endhighlight %}

## Abbreviated function template (depuis C++20)

Les templates ont toujours été très verbeuses.

{% highlight cpp %}
template<class Lhs, class Rhs>
auto sum(Lhs lhs, Rhs rhs) -> auto
{
	return lhs + rhs;
}
{% endhighlight %}

Depuis C++20 ([P1141R2](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1141r2.html)), il est possible d'utiliser ``auto`` comme syntaxe alternative aux templates, améliorant grandement leur lisibilité:

{% highlight cpp %}
auto sum(auto lhs, auto rhs) -> auto
{
	return lhs + rhs;
}
{% endhighlight %}

Cette syntaxe rend l'écriture **concise** et **lisible**, notamment lorsqu'on adopte une [**programmation générique sans types explicites**](/articles/cpp/programmation_generique).

### Pourquoi 6 ans après les lambdas génériques ? {#pourquoi-6-ans-apres-les-lambdas-generiques}

L'utilisation d'``auto`` en paramètre est apparue pour la toute première fois en **C++14**, mais **exclusivement pour les [lambdas génériques](#lambdas-generiques-depuis-c14)** ([N3649](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3649.html)). L'objectif était de **simplifier l'utilisation des algorithmes de la STL** ([N3559](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3559.pdf), [N3418](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3418.pdf)) (comme ``std::for_each`` ou ``std::transform``) sans devoir coder manuellement des **foncteurs templatés**. Cette évolution était facile à intégrer pour le comité car l'opérateur templaté restait [**strictement confiné à la classe closure locale et anonyme** de la lambda](#lambdas-generiques-depuis-c14).

Dès la spécification technique des concepts ([Concepts TS N4377](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4377.pdf)), le comité a proposé d'étendre ce mécanisme aux **fonctions ordinaires** sous le nom d'**abbreviated function templates** ([N4377](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4377.pdf) introduit ce terme) pour uniformiser le langage avec les lambdas C++14 ([P0873R1 §3.1](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0873r1.html)). Cependant, cette syntaxe a fait l'objet d'un [**manque de consensus**](https://herbsutter.com/2017/07/15/trip-report-summer-iso-c-standards-meeting-toronto/) au sein du [comité WG21](/articles/cpp/history_and_philosophy#comite-iso-wg21), retardant son intégration dans le standard officiel. Le débat sur cette syntaxe concise (*terse syntax*), documenté notamment par [Bjarne Stroustrup dans P0694R0](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0694r0.pdf) et dans [P0873R1 §3.1](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0873r1.html), opposait deux visions :
- **L'opposition :** Plusieurs membres refusaient catégoriquement qu'une fonction ordinaire **ressemble visuellement à une fonction classique non-template** alors qu'elle crée silencieusement un template. Cela masque le fait que la fonction doit généralement être **définie dans un header** (pas de séparation `.hpp` / `.cpp`), altère les règles de **linkage et d'instanciation**, et peut générer du **code bloat** insidieux si le développeur croit appeler une fonction unique.
- **Les partisans :** Ils défendaient une **uniformisation du langage** entre lambdas et fonctions classiques, ainsi qu'une porte d'entrée naturelle et lisible pour les **Concepts** (par exemple écrire ``void sort(Sortable auto& c)`` plutôt que la syntaxe verbeuse ``template<Sortable T> void sort(T& c)``).

Le consensus n'a été trouvé qu'à la réunion de San Diego en novembre 2018 avec l'adoption du papier standard [P1141R2: Yet another approach for constrained declarations](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1141r2.html), intégrant officiellement les **Abbreviated Function Templates** dans **C++20**.

### Lambda générique vs Abbreviated function template : est-ce la même chose ? {#comparaison-lambda-generique-abbreviated-template}

Bien que reposant sur la même syntaxe concise, ces deux mécanismes fonctionnent très différemment :

| Caractéristique | [Lambda générique](#lambdas-generiques-depuis-c14) (C++14) | [Abbreviated Function Template](#abbreviated-function-template-depuis-c20) (C++20) |
|---|---|---|
| **Standard d'introduction** | C++14 ([N3649](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3649.html)) | C++20 ([P1141R2](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p1141r2.html)) |
| **Cible** | L'opérateur ``operator()`` d'une closure anonyme | Une fonction libre ou une fonction membre |
| **Désucrage compilateur** | ``struct Closure { template<typename T> auto operator()(T); };`` | ``template<typename T> auto f(T);`` |
| **Spécification explicite des types à l'appel** | Impossible en C++14/17 (il a fallu attendre C++20 et la syntaxe ``[]<typename T>(T x)`` via [P0428R2](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0428r2.pdf)) | Immédiatement possible : ``sum<int, double>(1, 2.5)`` |
| **Surcharge et ADL** | Ne participe pas à la surcharge de fonctions classiques (est un objet stocké dans une variable) | Participe à la résolution de surcharge (*overload resolution*) et à l'ADL |
| **Point commun** | **Dans les deux cas**, le paramètre est un **type dépendant (*dependent type*)**, imposant par exemple [la syntaxe ``var.template f<T>()``](#piege-types-dependants-auto-template) |

> Couplée aux **concepts** (par exemple ``auto process(std::ranges::input_range auto&& range)``), cette syntaxe permet une **programmation par contrat** où **les types de l'appelant se propagent naturellement sans créer de dépendance rigide à un conteneur** concret. Pour comprendre l'intérêt de cette approche lors des refactorisations et des montées de version de dépendances, consultez le [**Guide de refactorisation, migration et modernisation d'une codebase C++**](/articles/cpp/refactoring_and_modernization#4-templates-auto-et-programmation-par-contrat).

> Attention, derrière ses airs de [placeholder type specifiers](#placeholder-type-specifiers-depuis-c11), il s'agit ici bien de **types templatés**.<br>
> Une template n'est **pas toujours souhaitable** : elle impose généralement de définir la fonction dans un header (`.hpp`) ce qui allonge le temps de compilation. Par exemple, dans `sum`, on pourrait préférer contraindre `lhs` et `rhs` à partager un même type (`template<class T> auto sum(T lhs, T rhs)`) ou utiliser un type concret plutôt que d'autoriser n'importe quelle paire de types supportant `+`. Il ne faut donc utiliser ``auto`` en paramètre que si une template est réellement souhaitée.
{: .block-warning }

> Notez aussi que les deux paramètres de ``auto sum(auto lhs, auto rhs) -> auto`` auront chacun leur propre type template.<br>
> Ils ne partageront pas un type template commun.<br>
> Ca équivaut à ``template<class T1, class T2> auto sum(T1 lhs, T2 rhs) -> auto``<br>
> Pas à: ``template<class T> auto sum(T lhs, T rhs) -> auto``
{: .block-warning }

> Contrairement aux templates classiques, il n'est **pas possible** de spécifier un **type par défaut** pour un **paramètre ``auto``**. Si vous avez besoin qu'un argument ait un type par défaut s'il n'est pas fourni, vous devrez repasser par une **syntaxe template classique**.

{% highlight cpp %}
// Ne permet pas d'appeler f() sans argument
void f(auto x = 0);

f(); // Erreur: déduction de 'auto' impossible
f<int>(); // Ok: le type est explicitement fourni
{% endhighlight %}

{% highlight cpp %}
// Ok, f() est possible
template<class T = int>
void f(T x = 0);

f(); // Ok: T est int
{% endhighlight %}

Lorsque templates et paramètres ``auto`` sont combinés, cela équivaut à avoir les types des paramètres ``auto`` après les templates:

{% highlight cpp %}
template<class Lhs>
void sum(Lhs lhs, auto rhs);
{% endhighlight %}

Equivaut à:

{% highlight cpp %}
template<class Lhs, class Rhs>
void sum(Lhs lhs, Rhs rhs);
{% endhighlight %}

Comme avec les templates, il est toujours possible de faire des *variadic template* avec ``auto``:

{% highlight cpp %}
auto sum(auto... types) -> auto
{
	return (types + ...);
}
{% endhighlight %}

### Propagation complète des types : combiner ``auto`` en paramètre et en retour {#propagation-complete-des-types}

Combiner [``auto`` en **paramètre de fonction** (C++20)](#abbreviated-function-template-depuis-c20) (contraint par un **concept**) et [``auto`` en **type de retour** (C++14)](#auto-as-a-return-type-depuis-c14) permet une **propagation bidirectionnelle des types** de l'appelant.

Imaginons une bibliothèque qui imposerait ses propres types concrets (par exemple ``QList<QString>`` de Qt) : l'appelant qui travaille avec des types standards (``std::vector<std::string>``) serait contraint de convertir ses données à l'entrée puis à la sortie.

En remplaçant les types figés par des **concepts couplés à ``auto``** :
{% highlight cpp %}
// Rigide : force l'appelant à convertir vers les types de la bibliothèque
QList<QString> filterNonEmpty(const QList<QString>& items);

// Souple (C++20) : propage le type de l'appelant en entrée ET en sortie
auto filterNonEmpty(std::ranges::input_range auto&& items)
{
    auto result = std::decay_t<decltype(items)>{};
    for (const auto& item : items)
    {
        if (not std::ranges::empty(item))
            result.push_back(item);
    }
    return result;
}
{% endhighlight %}

- **A l'entrée** : le paramètre ``auto`` contraint par un concept **accepte directement le type de l'appelant** (``std::vector``, ``QList``, etc.) **sans conversion imposée**.
- **A la sortie** : le type de retour ``auto`` (récupéré par l'appelant avec ``auto filtered = filterNonEmpty(myVector);``) propage le type résultant dans l'autre direction, **sans que l'appelant subisse les choix de la bibliothèque**.

Couplée aux fonctions de [`std::ranges`](https://en.cppreference.com/w/cpp/ranges) (comme [`std::ranges::empty`](https://en.cppreference.com/w/cpp/ranges/empty) plutôt que `.empty()`), cette approche produit un code bien plus générique : elle fonctionne non seulement avec les **conteneurs standards ou tiers**, mais aussi avec les **tableaux C classiques** (`T[N]`) et **tout type personnalisé** (*user-defined*) compatible.<br>
C'est d'ailleurs **la philosophie même de la bibliothèque standard**, notamment à travers :
- [`<iterator>`](https://en.cppreference.com/w/cpp/header/iterator) : [`std::begin`](https://en.cppreference.com/w/cpp/iterator/begin), [`std::end`](https://en.cppreference.com/w/cpp/iterator/end), [`std::size`](https://en.cppreference.com/w/cpp/iterator/size), [`std::empty`](https://en.cppreference.com/w/cpp/iterator/empty), etc.
- [`<algorithm>`](https://en.cppreference.com/w/cpp/algorithm) : [`std::find_if`](https://en.cppreference.com/w/cpp/algorithm/find), [`std::transform`](https://en.cppreference.com/w/cpp/algorithm/transform), [`std::sort`](https://en.cppreference.com/w/cpp/algorithm/sort), etc.
- [`<ranges>`](https://en.cppreference.com/w/cpp/ranges) : [`std::ranges::begin`](https://en.cppreference.com/w/cpp/ranges/begin), [`std::ranges::size`](https://en.cppreference.com/w/cpp/ranges/size), [`std::views::filter`](https://en.cppreference.com/w/cpp/ranges/filter_view), [`std::views::transform`](https://en.cppreference.com/w/cpp/ranges/transform_view), [`std::ranges::sort`](https://en.cppreference.com/w/cpp/algorithm/ranges/sort), etc.

> En somme, comme le souligne [Herb Sutter dans le GotW #94 (point 2)](https://herbsutter.com/2013/08/12/gotw-94-solution-aaa-style-almost-always-auto/), on code le plus souvent **par rapport à des interfaces plutôt qu'à des types concrets**.
>
> Autrement dit, **peu importe** qu'une variable soit **exactement** un ``std::string``, un ``std::string_view`` ou un ``const char*``, **tant que l'interface garantit** qu'il s'agit d'une **chaîne manipulable comme telle**.

### Piège des types dépendants : quand ``auto`` force la syntaxe ``variable.template function<T>()`` {#piege-types-dependants-auto-template}

L'utilisation de ``auto`` en [paramètre d'une fonction (C++20)](#abbreviated-function-template-depuis-c20) ou d'une [lambda générique (C++14)](#lambdas-generiques-depuis-c14) cache une conséquence importante : **le paramètre ainsi déclaré a un type template dépendant (*dependent type*)**.

Sous le capot, lorsqu'une lambda reçoit un paramètre ``auto`` (que ce soit par valeur ``auto``, référence ``auto&``, référence constante ``const auto&`` ou *forwarding reference* ``auto&&``) :
{% highlight cpp %}
auto maLambda = [](auto var) {
	// ...
};
{% endhighlight %}

le compilateur génère une [classe closure](/articles/cpp/lambdas#sucre-syntaxique-closure-class) dont l'``operator()`` est templaté :
{% highlight cpp %}
struct Closure
{
	template<typename T>
	auto operator()(T var) const
	{
		// 'var' est de type T, un type dépendant du template
	}
};
{% endhighlight %}

> De même, pour une fonction ordinaire utilisant la syntaxe concise ([abbreviated function template](#abbreviated-function-template-depuis-c20)) comme ``void f(auto var)``, le compilateur génère une fonction templatée ``template<typename T> void f(T var)``. Dans les deux cas, le paramètre ``var`` est d'un [type dépendant](https://en.cppreference.com/cpp/language/dependent_name#Type-dependent_expressions).

#### Le problème de la résolution en deux phases ([*Two-Phase Name Lookup*](https://en.cppreference.com/w/cpp/language/dependent_name#Lookup_rules))

Prenons une structure disposant d'une fonction membre template :

{% highlight cpp %}
struct Object
{
	template<typename T>
	T function() const;
};
{% endhighlight %}

En C++, le compilateur analyse le code template en deux étapes distinctes :
1. **Première phase (avant instanciation) :** Le compilateur vérifie la syntaxe du code sans connaître les types concrets qui seront substitués.
2. **Deuxième phase (à l'instanciation) :** Le code spécialisé est compilé avec le type concret effectif.

Lors de la première phase, si vous manipulez cet objet à travers un paramètre ``auto`` et tentez d'appeler sa méthode template avec des arguments explicites entre chevrons :

{% highlight cpp %}
auto lambda = [](auto& object) {
	int result = object.function<int>(); // Erreur de compilation !
};
{% endhighlight %}

Pendant la première phase, le compilateur ne connaît pas encore la définition de ``object`` (son type dépend du paramètre template). Face au chevron ``<``, la grammaire C++ tranche par défaut en considérant ``<`` comme l'opérateur de comparaison **"inférieur à"** :
``(object.function < int) > ()``

Le compilateur émet alors l'erreur :
``error: use 'template' keyword to treat 'function' as a dependent template name``

#### La désambiguïsation obligatoire : [``object.template function<T>()``](https://en.cppreference.com/w/cpp/language/dependent_name#The_template_disambiguator_for_dependent_names)

Pour certifier au compilateur que le nom qui suit le point ou la flèche (``.`` ou ``->``) est bel et bien un template et non une variable membre comparée avec ``<``, la norme C++ ([[temp.names]](https://eel.is/c++draft/temp.names)) **impose** d'insérer le mot-clé ``template`` :

{% highlight cpp %}
auto lambda = [](auto& object) {
	int result = object.template function<int>(); // Pas très beau, mais nécessaire
};
{% endhighlight %}

#### Comment s'affranchir de ce fardeau syntaxique ?

Puisque manipuler un objet via ``auto`` impose cette syntaxe verbeuse dès qu'une fonction membre template prend des types explicites entre chevrons, plusieurs approches permettent de concevoir ou d'utiliser ces APIs plus confortablement :

1. **Typer explicitement le paramètre :**
   En écrivant ``[](Object& object)`` au lieu de ``[](auto& object)``, le paramètre n'a **plus de type dépendant**. Le compilateur **connaît sa classe dès la première phase d'analyse**, et ``object.function<int>()`` compile naturellement sans aucun mot-clé ``template``.
2. **Privilégier une fonction libre template :**
   En appelant une fonction libre template comme ``function<int>(object)`` au lieu d'une fonction membre ``object.template function<int>()``, la syntaxe avec chevrons ne nécessite aucun mot-clé ``template`` désambiguïsateur, car le nom de fonction libre est résolu par recherche ordinaire ou *ADL*.
3. **Déduire le type par étiquette (*Type Tag*) :**
   Plutôt que de spécifier le type entre chevrons sur l'appel membre, l'API peut accepter un [``std::type_identity<T>``](https://en.cppreference.com/w/cpp/types/type_identity) (C++20) en paramètre. Le type est alors déduit par le compilateur, éliminant tout chevron sur l'appel :

{% highlight cpp %}
struct Object
{
	template<typename T>
	auto function(std::type_identity<T>) const -> auto
	{
		// 'T' est déduit depuis le tag et s'utilise exactement comme un paramètre template classique:
		return T{};
	}
};

auto lambda = [](auto& object) {
	// T est déduit à partir de l'argument: aucun chevron sur l'appel et aucun mot-clé 'template'
	auto result = object.function(std::type_identity<int>{});
};
{% endhighlight %}

## auto cast (depuis C++23)

Une manière **générique** d'obtenir la copie d'un objet en C++ est ``auto variable = x;``, mais une telle copie est une [lvalue](/articles/cpp/value_categories#lvalue).

``auto(a)`` (ou ``auto{x}``) permet d'obtenir une copie sous forme de [prvalue](/articles/cpp/value_categories#prvalue), ce qui peut être utile pour transmettre cet objet en paramètre à une fonction.

{% highlight cpp %}
function(auto(expr));
function(auto{expr});
{% endhighlight %}

Cette écriture permet de dire **explicitement** au compilateur de faire une copie.<br>
Mais c'est également un **outil sémantique pour signifier aux développeurs de l'intention de faire une copie**.

Cela revient à écrire:
{% highlight cpp %}
function(std::decay_t<decltype(expr)>(expr));
function(std::decay_t<decltype(expr)>{expr});
{% endhighlight %}

Mais avec une syntaxe intégrée au langage.

> On parle ici de faire une ["decay-copy"](https://en.cppreference.com/cpp/standard_library/decay-copy).<br>
> A savoir aussi que ``auto(expr)``/``auto{expr}`` est une [no-op](https://en.wikipedia.org/wiki/NOP_(code)) si ``expr`` est déjà une *prvalue* ([Source](https://en.cppreference.com/cpp/standard_library/decay-copy)).

> Le fait qu'``auto(expr)``/``auto{expr}`` fasse un ["decay-copy"](https://en.cppreference.com/cpp/standard_library/decay-copy) signifie également que les tableaux (ex: ``int[N]``) sont convertis en pointeurs (ex: ``int*``) ([Documentation ``std::decay_t``](https://en.cppreference.com/cpp/types/decay)).<br>
> Pour préserver le type tableau, il faut utiliser [``auto`` (Placeholder type specifiers)](#placeholder-type-specifiers-depuis-c11) ou [``decltype(auto)``](#decltypeauto-depuis-c14).
{: .block-warning }

A première vue on pourrait penser que ça ne répond à aucun besoin réel.<br>
Mais regardons [la motivation](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p0849r8.html#Motivation) derrière cet ajout:

Prenons le code suivant, dans lequel on veut supprimer toute occurrence de la première valeur (``"A"``):
{% highlight cpp linenos highlight_lines="3" %}
void erase_all_of_first(auto& container)
{
	std::erase(container, container.front());
}

int main()
{
	auto values = std::vector<std::string>{"A", "A", "B", "C", "D", "B", "B"};
	erase_all_of_first(values);
	std::println("{}", values);
}
{% endhighlight %}

{% highlight console %}
["B", "C", "D"]
{% endhighlight %}
Les deux occurrences de ``"A"`` ont bien été supprimées, mais où sont passées les autres occurrences de ``"B"`` ?

Regardons comment fonctionne la fonction [``std::erase``](https://en.cppreference.com/cpp/container/vector/erase2). Elle se présente comme suit:
{% highlight cpp %}
template<class T, class Alloc, class U>
constexpr typename std::vector<T, Alloc>::size_type erase(std::vector<T, Alloc>& c, const U& value);
{% endhighlight %}

Elle prend une **référence** sur un ``std::vector`` ainsi qu'une **référence constante** sur l'élément à rechercher et **à supprimer** dans le conteneur.

[La documentation](https://en.cppreference.com/cpp/container/vector/erase2) nous dit que la fonction [``std::erase``](https://en.cppreference.com/cpp/container/vector/erase2) supprime chaque élément du conteneur ``c`` égal à l'argument ``value`` de la manière suivante:
{% highlight cpp linenos %}
auto it = std::remove(c.begin(), c.end(), value);
auto r = c.end() - it;
c.erase(it, c.end());
return r;
{% endhighlight %}
Or, [``std::remove``](https://en.cppreference.com/cpp/algorithm/remove) ne supprime pas réellement d'éléments, mais [les réorganise](https://en.cppreference.com/cpp/algorithm/remove#Possible_implementation): il déplace vers le début du conteneur les éléments à conserver, **en écrasant les éléments à supprimer** par ces affectations.

Cela signifie que ``container.front()``, passé par référence constante à ``std::erase``, **peut être modifié pendant l'appel**, notamment si sa position est réutilisée pour stocker une autre valeur (comme ``"B"`` dans l'exemple).

Résultat: la valeur utilisée dans la comparaison **est modifiée en cours de traitement** et **les suppressions deviennent incohérentes**.

Pour éviter cela, il faut s'assurer que la valeur passée à ``std::erase`` reste **indépendante** du conteneur pour éviter les effets de bord:
{% highlight cpp highlight_lines="3" %}
void erase_all_of_first(auto& container)
std::erase(container, auto{container.front()});
{% endhighlight %}

Ce qui nous donne:
{% highlight cpp linenos highlight_lines="3" %}
void erase_all_of_first(auto& container)
{
	std::erase(container, auto{container.front()});
}

int main()
{
	auto values = std::vector<std::string>{"A", "A", "B", "C", "D", "B", "B"};
	erase_all_of_first(values);
	std::println("{}", values);
}
{% endhighlight %}

{% highlight console %}
["B", "C", "D", "B", "B"]
{% endhighlight %}

``auto(expr)``/``auto{expr}`` a été proposé pour résoudre des situations comme celle-ci.

### Désambiguïsation syntaxique (depuis C++23)

L'introduction de [**``auto(x)``** comme expression de **cast (decay-copy)**](#auto-cast-depuis-c23) pourrait théoriquement entrer en conflit avec certaines **syntaxes de déclaration**.

Prenons l'exemple suivant:
{% highlight cpp %}
auto(s)()->N;
{% endhighlight %}

Ici, deux interprétations sont possibles pour le compilateur:
1. Une **déclaration de fonction** nommée ``s``, retournant un type ``N`` (les parenthèses autour du nom d'une fonction étant autorisées depuis le langage C).
2. Une **expression** : [un **cast** (copie) de ``s``](#auto-cast-depuis-c23), suivi d'un **appel de fonction** (``()``), puis d'un **accès au membre** ``N`` via l'opérateur ``->``. Dans ce cas, ``N`` ne serait pas un type, mais une variable membre de l'objet retourné.

> Pour lever toute ambiguïté, le langage applique une règle fondamentale héritée du C: **face à une ambiguïté syntaxique, la déclaration l'emporte toujours sur l'expression**.

C'est cette même philosophie qui est à l'origine du [**Most Vexing Parse**](#most-vexing-parse) abordé plus tôt. L'objectif est d'assurer la **stabilité et la cohérence du langage** : une syntaxe qui a toujours été interprétée comme une déclaration ne doit pas changer de sens suite à l'ajout de nouvelles fonctionnalités. Ainsi, ``auto(s)()->N;`` sera toujours traité comme une **déclaration de fonction**. Ce mécanisme garantit que l'arrivée du [**decay-copy**](#auto-cast-depuis-c23) ne casse pas la rétrocompatibilité des syntaxes existantes.

## Structured binding pack (depuis C++26)

Dans la continuité des [structured binding declaration](#structured-binding-declaration-depuis-c17), le C++26 ajoute la possibilité d'extraire des éléments d'un [pack](/articles/cpp/templates#pack) ([proposal](https://wg21.link/P1061R10), [approval](https://wg21.link/P1061R9/status)).

Cette fonctionnalité n'est [pas encore supportée par les compilateurs](https://en.cppreference.com/cpp/26) à l'heure où j'écris.
On peut cependant la trouver en experimental [sur Clang](https://godbolt.org/z/ea45Wx5Wh).

Ce n'est pas une nouvelle fonctionnalité à proprement parler, il s'agit en fait d'une extension des [structured binding declaration](#structured-binding-declaration-depuis-c17) leur permettant de supporter les [pack](/articles/cpp/templates#pack).

{% highlight cpp linenos highlight_lines="4" %}
auto container = std::tuple{1, 2, 3};

auto [x, y, z] = container;
auto [...values] = container; // values contient les valeurs 1, 2 et 3
{% endhighlight %}

Pour [rappel](/articles/cpp/templates#pack), un pack est un outil de **metaprogrammation** fonctionnant dans le **contexte d'une template**.<br>
Les *structured binding pack* sont donc utilisables **uniquement dans des fonctions templatées** (dans une "templated region"):

{% highlight cpp linenos highlight_lines="6" %}
auto main() -> int
{
    auto container = std::tuple{1, 2, 3};

	[[maybe_unused]] auto [x, y, z] = container; // Ok
    [[maybe_unused]] auto [...values] = container; // error: pack declaration outside of template
}
{% endhighlight %}

Dans le contexte d'une template:
{% highlight cpp linenos highlight_lines="1" %}
template<class Container>
auto function(Container container) -> void
{
    [[maybe_unused]] auto [...values] = container; // Ok
}
{% endhighlight %}

Ou écrit plus simplement:
{% highlight cpp linenos %}
auto function(auto container) -> void // Fonction template (le type du paramètre container est templaté)
{
    [[maybe_unused]] auto [...values] = container; // Ok
}
{% endhighlight %}

> Ce sujet a levé beaucoup d'interrogations pour rendre les *structured binding pack* utilisables **dans des fonctions non templatées**. Impliquant qu'une notion d'"**implicit template region**" soit ajoutée au langage pour les supporter.
>
> Bien qu'une notion d'"implicit template region" ait été [testée dans Clang](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p1061r10.html#implementation-experience), elle a été [jugée trop complexe à implémenter et abandonnée](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p1061r10.html#removing-packs-outside-of-templates) dans la version finale.

Pour poursuivre sur les différents usages de cette fonctionnalité, le pack n'est pas obligé de contenir tous les éléments du conteneur. Il est possible d'en décomposer quelques-uns avant ou après celui-ci.

{% highlight cpp linenos %}
auto container = std::tuple{1, 2, 3};

auto [x, ...others] = container; // Ok: x contient 1; Et others contient 2 et 3
auto [...others, z] = container; // Ok: z contient 3; Et others contient 1 et 2
{% endhighlight %}

Le pack peut également être vide si tous les éléments sont déjà décomposés dans des variables à part.
{% highlight cpp linenos %}
auto container = std::tuple{1, 2, 3};

auto [x, y, z, ...others] = container; // Ok: others est vide
auto [x, y, z, w, ...others] = container; // error: structured binding size is too small
{% endhighlight %}

En revanche il ne peut pas y avoir plusieurs packs dans la même *structured binding declaration*.
{% highlight cpp %}
auto [...pack1, ...pack2] = container; // error: multiple packs in structured binding declaration
{% endhighlight %}

### Exemples de *structured binding pack*

Il n'est parfois pas très clair des possibilités qu'apporte qu'une telle fonctionnalité, c'est pourquoi je vous présente quelques exemples d'utilisation:

Une fonction ``print`` qui affiche une liste de valeurs de types variés:
{% highlight cpp linenos highlight_lines="3" %}
auto print(const auto& tuple) -> void
{
    const auto& [...values] = tuple;
    (std::cout << ... << values) << "\n";
}

auto main() -> int
{
    auto tuple = std::make_tuple(1, 2, 3, "soleil");
    print(tuple);
}
{% endhighlight %}

{% highlight console %}
123soleil
{% endhighlight %}

> Ceci est un exemple, privilégiez la fonction [``std::print``](https://en.cppreference.com/cpp/io/print) dans vos projets.

Une fonction de print un peu plus poussée qui affiche les variables membres d'une structure passée en paramètre:
{% highlight cpp linenos highlight_lines="10" %}
struct Data
{
    int id;
    double number;
    std::string name;
};

auto printFields(const auto& object, const auto& tupleLike) -> void
{
    const auto& [...fields] = tupleLike;
    std::cout << "Champs:\n";
    ([&] { std::cout << object.*fields << '\n'; }(), ...);
}

auto main() -> int
{
    auto data = Data{42, 3.14, "example"};
    auto fields = std::make_tuple(&Data::id, &Data::number, &Data::name);
    printFields(data, fields);
}
{% endhighlight %}

{% highlight console %}
Champs:
42
3.14
example
{% endhighlight %}

Une fonction qui appelle une fonction membre avec une liste d'arguments définis:
{% highlight cpp linenos highlight_lines="11" %}
struct Worker
{
    auto doWork(int id, const std::string& task) -> void
    {
        std::cout << "Worker " << id << " is performing task: " << task << '\n';
    }
};

auto invokeMemberFunction(auto func, const auto& tupleLike) -> void
{
    const auto& [thisPointer, ...arguments] = tupleLike;
    std::invoke(func, thisPointer, arguments...);
}

auto main() -> int
{
    auto worker = Worker{};
    auto taskInfo = std::make_tuple(&worker, 101, "Compile code");
    invokeMemberFunction(&Worker::doWork, taskInfo);
}
{% endhighlight %}

{% highlight console %}
Worker 101 is performing task: Compile code
{% endhighlight %}

> Ceci est un exemple, privilégiez la fonction [std::apply](https://en.cppreference.com/cpp/utility/apply) dans vos projets.

Une fonction qui transforme une structure en tuple:
{% highlight cpp linenos highlight_lines="10" %}
struct Data
{
    int id;
    double number;
    std::string name;
};

[[nodiscard]] auto toTuple(auto& object) -> auto
{
    auto& [...values] = object;
    return std::tie(values...);
}

auto main() -> int
{
    auto data = Data{42, 3.14, "example"};
    [[maybe_unused]] auto tuple = toTuple(data);
}
{% endhighlight %}

## Conclusion

Le mot-clef ``auto`` s'est étendu à de nombreux usages au fil des versions du C++, passant d'un rôle obsolète à une pierre angulaire du langage moderne.

Comme nous l'avons vu, ``auto`` améliore la lisibilité, réduit la verbosité et permet une [inférence de type](#placeholder-type-specifiers-depuis-c11) robuste, tout en apportant des fonctionnalités avancées telles que les [*structured bindings*](#structured-binding-declaration-depuis-c17) ou les [templates plus concis](#auto-in-template-parameters-depuis-c17).

Si **son adoption n'est pas universelle**, les principes d'[AAA (**Almost Always Auto**)](#aaa-almost-always-auto-depuis-c11) et d'[AA (**Always Auto**)](#aa-always-auto-depuis-c17) illustrent bien le chemin parcouru. Les débats sur la lisibilité ou les **risques de "types cachés"** restent valables, mais avec des noms de variables explicites et des outils comme des IDE modernes, **ces inconvénients deviennent mineurs** face aux nombreux avantages.

En somme, ``auto`` symbolise la modernisation du C++. Il offre des **solutions élégantes et génériques** tout en respectant les exigences de **performance et de sécurité**. En le maîtrisant, les développeurs disposent d'un levier puissant pour rendre leur code **plus propre, maintenable et générique**.

A titre personnel, je recommande une approche pragmatique: adopter ``auto`` **par défaut (AA) dans un code bien organisé** et opter pour des stratégies plus explicites **(AAA) sur les projets collaboratifs où le code historique ne serait pas assez explicite**, tout en laissant cette adoption évoluer progressivement au sein de l'équipe ([comme je le partage plus haut](#retour-experience-auto)). L'essentiel est désormais d'avoir toutes les billes en main pour vous positionner.

---

Aller plus loin:
- [Literals](/articles/cpp/literals)
- [Initialisation uniforme](/articles/cpp/uniform_initialization)
- [Templates](/articles/cpp/templates)
