[Specification](https://github.com/alexded/SportStats/wiki/Specification)

-----
### User Level
- [ ] :: [ ? ] :: [ Club : Rating ] :: [ Каждый клуб обладает значением текущего рейтинга ]
- [ ] :: [ ? ] :: [ Club : Rating : Formula ] :: [ Текущий рейтинг клуба рассчитывается на основании значений следующих параметров: рейтинг клуба в лиге, рейтинг UEFA клуба, рейтинг UEFA лиги клуба ]
- [ ] :: [ ? ] :: [ Club : Rating : Period Scope ] :: [ рейтинг можно рассчитывать на основании результатов клуба на протяжении нескольких последних лет ] 

### Interface Level
- [ ] :: [ ? ] :: [ Club : League Rating ]
- [ ] :: [ ? ] :: [ Club : UEFA Rating ] :: [ [UEFA Club Rating](http://www.uefa.com/memberassociations/uefarankings/club/index.html) ] :: [ Можно использовать всю информацию, какая есть, и рассчитывать рейтинг клуба на основании данных за разные интервалы времени - год, два, ..., пять. Или использовать разные весовые коэффициенты для учёта этих данных, чем свежее, тем важнее для итоговой оценки ]
- [ ] :: [ ? ] :: [ League : UEFA Rating ] :: [ [UEFA Country Rating](http://www.uefa.com/memberassociations/uefarankings/country/index.html) ]
- [ ] :: [ ? ] :: [ Rating Calculator : Club Rating ]
- [ ] :: [ ? ] :: [ Rating Calculator ] + [ Club ] = [ Club : Rating ]
- [ ] :: [ ? ] :: [ В расчёте значения рейтинга принимаются во внимание: текущие показатели клуба в розыгрыше лиги, UEFA-рейтинг лиги, UEFA-рейтинг клуба ]
- [ ] :: [ ? ] :: [ Рейтинг может быть рассчитан на конкретную дату ]
- [ ] :: [ ? ] :: [ Рейтинг лиги. Рассчитывается на основе рейтингов клубов ]