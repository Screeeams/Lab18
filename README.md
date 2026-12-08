# Домашнее задание к работе номер 18

## Условие задачи:

Описать структуру «Автомобиль» с полями: марка автомобиля, производитель, тип, год выпуска, дата регистрации. Вывести сведения об автомобиле, если он выпущен до 2005 года и зарегистрирован в этом году, Вариант 24

## 1.Алгоритм и блок схема:

### Алгоритм:

1.Начало  
2.Получение текущего времени через time(NULL) и localtime(&t), вычисление текущего года current_year = mytime->tm_year + 1900   
3.Ввод полей структуры Car: марка (c.brand), производитель (c.manufacturer), тип (c.type), год выпуска (c.year), дата регистрации (c.reg_day, c.reg_month, c.reg_year)   
4.Вывод введенных сведений об автомобиле с помощью функции put_car(c)   
5.Проверка условия: c.year < 2005 && c.reg_year == current_year   
6.Если условие истинно — вывод сообщения о соответствии условию и повторный вывод данных через put_car(c), иначе — вывод сообщения о том, что автомобиль не подходит под условие   
7.Конец  

### Блок-схема:

<img width="1752" height="2336" alt="image" src="https://github.com/user-attachments/assets/85c0ebf3-0e9b-49bc-a03d-868b17653138" />


## 2.Реализация программы

```c
typedef struct {
	char brand[50];
	char manufacturer[50];
	char type[50];
	int year;
	int reg_day;
	int reg_month;
	int reg_year;
} Car;

void put_car(Car c) {
	printf("\nМарка автомобиля: %s\n", c.brand);
	printf("Производитель: %s\n", c.manufacturer);
	printf("Тип: %s\n", c.type);
	printf("Год выпуска: %d\n", c.year);
	printf("Дата регистрации: %02d.%02d.%d\n", c.reg_day, c.reg_month, c.reg_year);
}

int main() {
	setlocale(LC_ALL, "RUS");

	struct tm* mytime;
	time_t t = time(NULL);
	mytime = localtime(&t);

	Car c;
	int current_year = mytime->tm_year + 1900;

	puts("Введите марку автомобиля:");
	scanf("%49s", c.brand);

	puts("Введите производителя:");
	scanf("%49s", c.manufacturer);

	puts("Введите тип автомобиля:");
	scanf("%49s", c.type);

	puts("Введите год выпуска:");
	scanf("%d", &c.year);

	puts("Введите дату регистрации (день месяц год через пробел):");
	scanf("%d %d %d", &c.reg_day, &c.reg_month, &c.reg_year);

	put_car(c);

	if (c.year < 2005 && c.reg_year == current_year) {
		puts("\nАвтомобиль подходит под условие (выпущен до 2005 года и зарегистрирован в этом году):");
		put_car(c);
	}
	else {
		puts("\nАвтомобиль не подходит под условие.");
	}

	return 0;
}
```

## 3.Вывод: Я написал консольную программу на C с использованием пользовательской структуры Car и системного времени для ввода данных об автомобиле, их вывода и проверки года выпуска и регистрации

## 4.Информация о разработчике:

Серебряков Артем Григорьевич, бТИИ-261
