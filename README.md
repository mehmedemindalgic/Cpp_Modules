# Cpp_Modules

<p>
  <a href="#english">English</a> • <a href="#turkce">Türkçe</a>
</p>

---

<a id="english"></a>

## English

### Overview

A complete collection of the **42 C++ Modules (`Cpp_Module00` – `Cpp_Module09`)**, covering 10 modules and 35 exercises designed to teach Object-Oriented Programming (OOP) and core C++ fundamentals under the **C++98** standard (`-Wall -Wextra -Werror -std=c++98`).

The repository progresses from basic I/O streams, classes, and memory management all the way to Orthodox Canonical Form, polymorphism, exception handling, type casting, templates, STL containers, and algorithmic problem solving.

### Modules Overview

| Module | Core Topics | Exercises & Executables |
| :--- | :--- | :--- |
| **`Cpp_Module00`** | Namespaces, classes, member functions, stdio streams, initialization lists, `static`, `const` | `ex00` (`megaphone`), `ex01` (`phonebook`) |
| **`Cpp_Module01`** | Memory allocation (`new`/`delete`), pointers vs. references, file streams, member function pointers, `switch` | `ex00` (`zombie`), `ex01` (`zombie`), `ex02` (`brain`), `ex03` (`human`), `ex04` (`files`), `ex05` (`harl`), `ex06` (`harlFilter`) |
| **`Cpp_Module02`** | Ad-hoc polymorphism, operator overloading, Orthodox Canonical Form, fixed-point arithmetic | `ex00` (`fixed`), `ex01` (`fixed`), `ex02` (`fixed`) |
| **`Cpp_Module03`** | Inheritance, constructor/destructor chaining, access specifiers | `ex00` (`ClapTrap`), `ex01` (`ScavTrap`), `ex02` (`FragTrap`) |
| **`Cpp_Module04`** | Subtype polymorphism, virtual destructors, deep copy, abstract classes, interfaces | `ex00` (`Animal`), `ex01` (`Animal`), `ex02` (`AAnimal`), `ex03` (`Interface`) |
| **`Cpp_Module05`** | Repetition and exception handling (`try`/`catch`, custom `std::exception` subclasses) | `ex00` (`bureaucrat`), `ex01` (`bureaucrat`), `ex02` (`bureaucrat`), `ex03` (`bureaucrat`) |
| **`Cpp_Module06`** | C++ casts (`static_cast`, `reinterpret_cast`, `dynamic_cast`), scalar conversion, runtime type identification | `ex00` (`convert`), `ex01` (`serializer`), `ex02` (`base`) |
| **`Cpp_Module07`** | Function templates, template iteration, generic class templates (`Array<T>`) | `ex00` (`whatever`), `ex01` (`iter`), `ex02` (`array`) |
| **`Cpp_Module08`** | Templated containers, iterators, STL algorithms, extending `std::stack` | `ex00` (`easyfind`), `ex01` (`span`), `ex02` (`mutantstack`) |
| **`Cpp_Module09`** | Applied STL containers (`std::map`, `std::stack`, `std::vector`, `std::deque`), parsing, and sorting | `ex00` (`btc`), `ex01` (`RPN`), `ex02` (`PmergeMe`) |

### Module Highlights

- **`Cpp_Module00`:** Implements `megaphone` (command-line uppercase converter) and `PhoneBook` / `Contact` (interactive CLI phonebook supporting `ADD`, `SEARCH`, and `EXIT` with up to 8 contacts).
- **`Cpp_Module01`:** Explores stack vs. heap allocation (`Zombie`, `newZombie`, `randomChump`, `zombieHorde`), references (`HumanA`, `HumanB`, `Weapon`), file string replacement (`files`), and member function pointer dispatch (`Harl`, `harlFilter`).
- **`Cpp_Module02`:** Builds a fixed-point number class (`Fixed`) in Orthodox Canonical Form with integer/float conversions, comparison and arithmetic operators, increment/decrement operators, and `min`/`max` overloads.
- **`Cpp_Module03`:** Demonstrates class inheritance hierarchies through `ClapTrap`, `ScavTrap` (guard gate mode), and `FragTrap` (high-fives request).
- **`Cpp_Module04`:** Implements runtime polymorphism (`Animal`, `Dog`, `Cat` vs. non-virtual `WrongAnimal`/`WrongCat`), deep-copied `Brain` ownership, abstract base classes (`AAnimal`), and interface-based materia management (`AMateria`, `Ice`, `Cure`, `ICharacter`, `Character`, `IMateriaSource`, `MateriaSource`).
- **`Cpp_Module05`:** Models grade-bounded `Bureaucrat` and form hierarchies (`Form`, `AForm`, `ShrubberyCreationForm`, `RobotomyRequestForm`, `PresidentialPardonForm`) with custom exceptions and an `Intern` factory class.
- **`Cpp_Module06`:** Covers `ScalarConverter` (converting string literals to `char`, `int`, `float`, `double`), pointer serialization/deserialization (`Serializer` via `uintptr_t`), and runtime type identification (`Base`, `A`, `B`, `C`).
- **`Cpp_Module07`:** Implements generic `swap`, `min`, `max` templates (`whatever.hpp`), array iteration template (`iter.hpp`), and a bounds-checked dynamic `Array<T>` class template (`Array.hpp`).
- **`Cpp_Module08`:** Implements `easyfind` for generic STL containers, `Span` (shortest/longest span calculation), and `MutantStack<T>` exposing underlying iterators (`iterator`, `const_iterator`, `reverse_iterator`, `const_reverse_iterator`) on top of `std::stack`.
- **`Cpp_Module09`:**
  - `ex00` (`btc`): `BitcoinExchange` parses `data.csv` into `std::map<std::string, double>` and evaluates historical BTC values from an input file.
  - `ex01` (`RPN`): Evaluates Reverse Polish Notation arithmetic expressions using `std::stack`.
  - `ex02` (`PmergeMe`): Sorts positive integer sequences using both `std::vector<int>` and `std::deque<int>` and compares execution times.

### Repository Structure

```text
Cpp_Modules/
├── Cpp_Module00/   # ex00 - ex01
├── Cpp_Module01/   # ex00 - ex06
├── Cpp_Module02/   # ex00 - ex02
├── Cpp_Module03/   # ex00 - ex02
├── Cpp_Module04/   # ex00 - ex03
├── Cpp_Module05/   # ex00 - ex03
├── Cpp_Module06/   # ex00 - ex02
├── Cpp_Module07/   # ex00 - ex02
├── Cpp_Module08/   # ex00 - ex02
└── Cpp_Module09/   # ex00 - ex02
```

Each exercise folder contains its own source files (`.cpp`, `.hpp`) and `Makefile`.

### Build & Usage

#### Prerequisites

- A C++98-compatible compiler (`c++` / `clang++` / `g++`)
- `make`

#### Compiling an Exercise

Navigate to any exercise directory and run `make`:

```bash
cd Cpp_Module00/ex00
make
```

Standard Makefile targets supported across exercises:

- `make` — compiles the exercise executable
- `make clean` — removes object files (where applicable)
- `make fclean` — removes object files and the compiled binary
- `make re` — performs a clean rebuild

#### Usage Examples

```bash
# Module 00 - ex00: Megaphone
cd Cpp_Module00/ex00 && make
./megaphone "shhhhh... I think the students are asleep..."

# Module 00 - ex01: PhoneBook (interactive: ADD, SEARCH, EXIT)
cd Cpp_Module00/ex01 && make
./phonebook

# Module 01 - ex04: File string replacement
cd Cpp_Module01/ex04 && make
./files <FileName> <Source> <Destination>

# Module 01 - ex06: Harl filter
cd Cpp_Module01/ex06 && make
./harlFilter WARNING

# Module 06 - ex00: Scalar converter
cd Cpp_Module06/ex00 && make
./convert 42.0f

# Module 09 - ex00: Bitcoin Exchange
cd Cpp_Module09/ex00 && make
./btc input.txt

# Module 09 - ex01: Reverse Polish Notation calculator
cd Cpp_Module09/ex01 && make
./RPN "8 9 * 9 - 9 - 9 - 4 - 1 +"

# Module 09 - ex02: PmergeMe
cd Cpp_Module09/ex02 && make
./PmergeMe 3 5 9 7 4
```

---

<a id="turkce"></a>

## Türkçe

<p>
  <a href="#english">↑ English</a>
</p>

### Genel Bakış

**42 müfredatı** kapsamında **C++98** standardı (`-Wall -Wextra -Werror -std=c++98`) ile geliştirilmiş, **10 modül ve 35 alıştırmadan** oluşan kapsamlı **C++ Modülleri (`Cpp_Module00` – `Cpp_Module09`)** koleksiyonu.

Bu repo; temel giriş/çıkış akışları, sınıflar ve bellek yönetiminden başlayarak Ortodoks Kanonik Form (Orthodox Canonical Form), çok biçimlilik (polymorphism), istisna yönetimi (exception handling), tür dönüşümleri (casts), şablonlar (templates), STL konteynerleri ve algoritmik problemlere kadar C++ ve Nesne Yönelimli Programlama (OOP) temellerini adım adım kapsar.

### Modül Özeti

| Modül | Temel Konular | Alıştırmalar ve Çıktı İkilileri |
| :--- | :--- | :--- |
| **`Cpp_Module00`** | İsim alanları (namespaces), sınıflar, üye fonksiyonlar, stdio akışları, başlatma listeleri, `static`, `const` | `ex00` (`megaphone`), `ex01` (`phonebook`) |
| **`Cpp_Module01`** | Bellek yönetimi (`new`/`delete`), işaretçiler ve referanslar, dosya akışları, üye fonksiyon işaretçileri, `switch` | `ex00` (`zombie`), `ex01` (`zombie`), `ex02` (`brain`), `ex03` (`human`), `ex04` (`files`), `ex05` (`harl`), `ex06` (`harlFilter`) |
| **`Cpp_Module02`** | Ad-hoc çok biçimlilik, operatör aşırı yükleme (operator overloading), Ortodoks Kanonik Form, sabit noktalı (fixed-point) aritmetik | `ex00` (`fixed`), `ex01` (`fixed`), `ex02` (`fixed`) |
| **`Cpp_Module03`** | Kalıtım (inheritance), kurucu/yıkıcı zincirleme, erişim belirleyiciler | `ex00` (`ClapTrap`), `ex01` (`ScavTrap`), `ex02` (`FragTrap`) |
| **`Cpp_Module04`** | Alt tür çok biçimliliği (subtype polymorphism), sanal yıkıcılar, derin kopyalama (deep copy), soyut sınıflar, arayüzler | `ex00` (`Animal`), `ex01` (`Animal`), `ex02` (`AAnimal`), `ex03` (`Interface`) |
| **`Cpp_Module05`** | İstisna yönetimi (`try`/`catch`, özel `std::exception` alt sınıfları) ve form/yetki kuralları | `ex00` (`bureaucrat`), `ex01` (`bureaucrat`), `ex02` (`bureaucrat`), `ex03` (`bureaucrat`) |
| **`Cpp_Module06`** | C++ tür dönüşümleri (`static_cast`, `reinterpret_cast`, `dynamic_cast`), skaler dönüşüm, çalışma zamanı tür tespiti | `ex00` (`convert`), `ex01` (`serializer`), `ex02` (`base`) |
| **`Cpp_Module07`** | Fonksiyon şablonları, şablon tabanlı dizi dolaşımı, jenerik sınıf şablonları (`Array<T>`) | `ex00` (`whatever`), `ex01` (`iter`), `ex02` (`array`) |
| **`Cpp_Module08`** | Şablon konteynerler, yineleyiciler (iterators), STL algoritmaları, `std::stack` genişletme | `ex00` (`easyfind`), `ex01` (`span`), `ex02` (`mutantstack`) |
| **`Cpp_Module09`** | Uygulamalı STL konteynerleri (`std::map`, `std::stack`, `std::vector`, `std::deque`), ayrıştırma ve sıralama | `ex00` (`btc`), `ex01` (`RPN`), `ex02` (`PmergeMe`) |

### Modül Detayları

- **`Cpp_Module00`:** Komut satırı argümanlarını büyük harfe çeviren `megaphone` ve en fazla 8 kişi saklayıp `ADD`, `SEARCH`, `EXIT` komutlarını destekleyen etkileşimli `PhoneBook` / `Contact` uygulaması.
- **`Cpp_Module01`:** Stack ve heap bellek tahsisi (`Zombie`, `newZombie`, `randomChump`, `zombieHorde`), referans kullanımı (`HumanA`, `HumanB`, `Weapon`), dosya içi metin değiştirme (`files`) ve üye fonksiyon işaretçileri ile seviye bazlı mesaj yönlendirme (`Harl`, `harlFilter`).
- **`Cpp_Module02`:** Ortodoks Kanonik Form kurallarına uygun, `int`/`float` dönüşümleri, karşılaştırma ve aritmetik operatörleri, artırma/azaltma operatörleri ve `min`/`max` aşırı yüklemeleri içeren `Fixed` (sabit noktalı sayı) sınıfı.
- **`Cpp_Module03`:** `ClapTrap` temel sınıfından türetilen `ScavTrap` (`guardGate`) ve `FragTrap` (`highFivesGuys`) sınıfları ile kalıtım hiyerarşisi.
- **`Cpp_Module04`:** Çalışma zamanı çok biçimliliği (`Animal`, `Dog`, `Cat` ve sanal olmayan `WrongAnimal`/`WrongCat` karşılaştırması), derin kopyalamalı `Brain` sınıfı, soyut `AAnimal` sınıfı ve arayüz tabanlı materia sistemi (`AMateria`, `Ice`, `Cure`, `ICharacter`, `Character`, `IMateriaSource`, `MateriaSource`).
- **`Cpp_Module05`:** Derece sınırlı `Bureaucrat` ve form hiyerarşisi (`Form`, `AForm`, `ShrubberyCreationForm`, `RobotomyRequestForm`, `PresidentialPardonForm`), özel istisna sınıfları ve form üreten `Intern` sınıfı.
- **`Cpp_Module06`:** Metin ifadelerini `char`, `int`, `float` ve `double` türlerine çeviren `ScalarConverter`, `uintptr_t` üzerinden işaretçi serileştirme/geri çevirme (`Serializer`) ve `dynamic_cast` ile gerçek tür tespiti (`Base`, `A`, `B`, `C`).
- **`Cpp_Module07`:** Jenerik `swap`, `min`, `max` şablonları (`whatever.hpp`), dizi üzerinde fonksiyon uygulayan `iter` şablonu (`iter.hpp`) ve sınır kontrollü dinamik `Array<T>` sınıf şablonu (`Array.hpp`).
- **`Cpp_Module08`:** STL konteynerlerinde arama yapan `easyfind`, en kısa/en uzun aralığı hesaplayan `Span` ve `std::stack` üzerine yineleyici (`iterator`, `const_iterator`, `reverse_iterator`, `const_reverse_iterator`) desteği ekleyen `MutantStack<T>`.
- **`Cpp_Module09`:**
  - `ex00` (`btc`): `BitcoinExchange`, `data.csv` veritabanını `std::map<std::string, double>` yapısına yükler ve girdi dosyasındaki tarih/miktar satırlarına göre Bitcoin değerini hesaplar.
  - `ex01` (`RPN`): `std::stack` kullanarak Ters Lehçe Gösterimi (Reverse Polish Notation) aritmetik ifadelerini hesaplar.
  - `ex02` (`PmergeMe`): Pozitif tam sayı dizilerini hem `std::vector<int>` hem de `std::deque<int>` ile sıralar ve çalışma sürelerini karşılaştırır.

### Proje Yapısı

```text
Cpp_Modules/
├── Cpp_Module00/   # ex00 - ex01
├── Cpp_Module01/   # ex00 - ex06
├── Cpp_Module02/   # ex00 - ex02
├── Cpp_Module03/   # ex00 - ex02
├── Cpp_Module04/   # ex00 - ex03
├── Cpp_Module05/   # ex00 - ex03
├── Cpp_Module06/   # ex00 - ex02
├── Cpp_Module07/   # ex00 - ex02
├── Cpp_Module08/   # ex00 - ex02
└── Cpp_Module09/   # ex00 - ex02
```

Her alıştırma dizini kendi kaynak dosyalarını (`.cpp`, `.hpp`) ve `Makefile` dosyasını içerir.

### Derleme ve Kullanım

#### Gereksinimler

- C++98 destekleyen bir derleyici (`c++` / `clang++` / `g++`)
- `make`

#### Bir Alıştırmayı Derleme

İlgili alıştırma dizinine geçip `make` komutunu çalıştırın:

```bash
cd Cpp_Module00/ex00
make
```

Alıştırmalarda kullanılan standart `Makefile` hedefleri:

- `make` — ilgili alıştırmanın çalıştırılabilir dosyasını derler
- `make clean` — ara nesne (`.o`) dosyalarını temizler (kullanılan modüllerde)
- `make fclean` — nesne dosyalarını ve derlenen ikili dosyayı siler
- `make re` — temizleyip baştan derler

#### Örnek Kullanımlar

```bash
# Module 00 - ex00: Megaphone
cd Cpp_Module00/ex00 && make
./megaphone "shhhhh... I think the students are asleep..."

# Module 00 - ex01: PhoneBook (etkileşimli: ADD, SEARCH, EXIT)
cd Cpp_Module00/ex01 && make
./phonebook

# Module 01 - ex04: Dosya içi metin değiştirme
cd Cpp_Module01/ex04 && make
./files <DosyaAdi> <KaynakMetin> <HedefMetin>

# Module 01 - ex06: Harl filtreleme
cd Cpp_Module01/ex06 && make
./harlFilter WARNING

# Module 06 - ex00: Skaler tür dönüştürücü
cd Cpp_Module06/ex00 && make
./convert 42.0f

# Module 09 - ex00: Bitcoin Exchange
cd Cpp_Module09/ex00 && make
./btc input.txt

# Module 09 - ex01: Ters Lehçe Gösterimi (RPN) hesaplayıcı
cd Cpp_Module09/ex01 && make
./RPN "8 9 * 9 - 9 - 9 - 4 - 1 +"

# Module 09 - ex02: PmergeMe
cd Cpp_Module09/ex02 && make
./PmergeMe 3 5 9 7 4
```
