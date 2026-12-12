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

- Карточка риска:[ `RISK-CHECKOUT-PHONE-001`](https://github.com/annnucia/CU_system_analysis_HW/blob/8613199cfd2cabc0f83624e8a1404fd2c7546d0e/RISK-CHECKOUT-PHONE-001.md)
- Git issue на исправление: [`ISSUE-CHECKOUT-PHONE-VALIDATION-001`](https://github.com/annnucia/CU_system_analysis_HW/issues/1)
- Критерии приёмки: [ `CHECKOUT-PHONE-ACCEPTANCE-CRITERIA`](https://git.culab.ru/a.belyakova/cu_system_analysis/-/blob/4fa9c78c373d5a62782f51021198323d4d12cc38/CHECKOUT-PHONE-ACCEPTANCE-CRITERIA.md)
- Оценка остаточного риска: [ `CHECKOUT-PHONE-RESIDUAL-RISK`](https://git.culab.ru/a.belyakova/cu_system_analysis/-/blob/4fa9c78c373d5a62782f51021198323d4d12cc38/CHECKOUT-PHONE-RESIDUAL-RISK.md)
- Скриншоты проблемы: [`artifacts`](https://git.culab.ru/a.belyakova/cu_system_analysis/-/tree/a9e3edf808b8f49cdbaa38e26846ec9c7de28c4c/artifacts)
