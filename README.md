## Описание работы

На тестовом стенде интернет-магазина канцелярии обнаружена проблема: при оформлении заказа поле контактного телефона принимает данные без проверки формата.

Из-за этого пользователь может оформить заказ с некорректным номером телефона, например:

```text
123
test
+7abc
0000000000
```

Проблема влияет на оформление заказа, связь с покупателем, доставку и качество персональных данных.

## Подготовленные материалы

- Карточка риска:[ `RISK-CHECKOUT-PHONE-001`](https://git.culab.ru/a.belyakova/cu_system_analysis/-/blob/0c0678518a70bc8cb2c1d273e31d11e89af44f06/RISK-CHECKOUT-PHONE-001.md)
- Git issue на исправление: [`ISSUE-CHECKOUT-PHONE-VALIDATION-001`](https://git.culab.ru/a.belyakova/cu_system_analysis/-/work_items/1)
- Критерии приёмки: [ `CHECKOUT-PHONE-ACCEPTANCE-CRITERIA`](https://git.culab.ru/a.belyakova/cu_system_analysis/-/blob/4fa9c78c373d5a62782f51021198323d4d12cc38/CHECKOUT-PHONE-ACCEPTANCE-CRITERIA.md)
- Оценка остаточного риска: [ `CHECKOUT-PHONE-RESIDUAL-RISK`](https://git.culab.ru/a.belyakova/cu_system_analysis/-/blob/4fa9c78c373d5a62782f51021198323d4d12cc38/CHECKOUT-PHONE-RESIDUAL-RISK.md)
- Скриншоты проблемы: [`artifacts`](https://git.culab.ru/a.belyakova/cu_system_analysis/-/tree/a9e3edf808b8f49cdbaa38e26846ec9c7de28c4c/artifacts)
