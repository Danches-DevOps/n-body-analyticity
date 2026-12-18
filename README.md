# Улучшенные универсальные оценки области аналитичности ньютоновской задачи N тел при регуляризации времени

**Даниил Афонин** · Препринт 1.0 · 18 декабря 2026 г. · Небесная механика

[Читать статью на русском языке](afonin-n-body-v1.pdf) · [Скачать техническое приложение](afonin-n-body-supplement-v1.zip) · [Обсудить выводы](https://github.com/Danches-DevOps/n-body-analyticity/issues)

## Может ли третье тело сузить полосу аналитичности?

В работе исследуется полуширина полосы комплексного времени, в которой гарантировано аналитическое продолжение решения для всех положительных масс и любых вещественных начальных скоростей при попарно различных начальных положениях. Использована замена времени (33) из работы [Antoñana, Chartier и Murua](https://arxiv.org/pdf/2103.12839v2#page=13).

Для двух тел предлагается точное значение $\beta_2=\pi(\sqrt{3/2}-1)$. Для трёх тел получены рабочие границы

$$0{,}60032011736 < \beta_3 \leq 0{,}70605683690.$$

Для любого конечного $N \geq 2$ в работе предложена нижняя оценка

$$\beta_N \geq \frac{\sqrt{\pi}\,\Gamma(3/4)}{4\,\Gamma(5/4)}+\frac{1}{800}.$$

Если доказательство подтвердится, гарантированная полуширина будет в 7,15 раза больше значения из [следствия 2, формулы (50)](https://arxiv.org/pdf/2103.12839v2#page=18). Множитель характеризует область аналитичности. Ускорение вычислений не измерялось.

В 11 конфигурациях с начальными скоростями, равными нулю, при удалении третьего тела найденная особенность приближается к β₂ сверху. Это наблюдение касается одной ветви. Возможность более близких особенностей в других конфигурациях остаётся открытой.

## Независимая проверка

В распакованном приложении откройте README.md для воспроизведения расчётов, notes/GUIDE.md для порядка чтения доказательства и experiment.html для интерактивного графика. Особенно полезны замечания к оценке нормированного поля, аргументу о фазах и переходу от отдельных вертикалей к целой полосе. При сообщении об ошибке укажите страницу или название файла и формулу.

Рабочая версия без внешнего научного рецензирования. Научный приоритет не установлен. При выводе, вычислениях и подготовке текста использовались ChatGPT и Claude.

## English summary

**Improved universal bounds on the analyticity domain of the Newtonian N-body problem under time renormalization** · Daniil Afonin

This working paper proposes an exact two-body constant and a lower bound for every finite N ≥ 2 under the time transformation in Eq. (33) of Antoñana, Chartier and Murua. The bound concerns the half-width of a complex-time strip. Whether a third body can reduce the optimal universal half-width below the two-body value remains open. Comments and counterexamples are welcome in English or Russian.

## Первоисточник

M. Antoñana, P. Chartier, A. Murua. [Majorant series for the N-body problem](https://doi.org/10.1080/00207160.2021.1962848). International Journal of Computer Mathematics 99 (1), 158–183, 2022.

