# Тестовое Антонов Максим Frontend

## Архитектура

```text
QuestionCard
├── QuestionCardStem (TipTap + KaTeX)
├── QuestionCardAnswers (массив answer options)
│   └── RadioButton (каждый answer с своей KaTeX/текстом)
├── QuestionCardActions
│   └── ButtonCheck/Next
└── QuestionCardExplanation (отображается после проверки)
    ├── ExplanationText
    └── DemoBlur (если в демо), с CTA
```

- `selectedAnswer` хранится внутри внешнего родительского, контекста или глобального стейта.
- `isChecked` хранится локально в карточке.
- `questionId` хранится в родителе / контексте / глобальном стейте, а передается пропсами. При смене должны сбрасываться все состояния текущей карточки, потому что это уже новый вопрос.
- `explanation` приходит с сервера, `error` и `loading` в локальном состоянии карточки.
- Чтобы защититься от быстрых кликов можно поставить debounce на frontend части, чтобы отправлялся только последний ответ после паузы или таймер на частоту ответов (условно странно если юзер отвечает каждую секунду на новый вопрос) с выскакивающим предупреждением в виде модалки. Также на backend можно отсылать 429 ошибку на любые API вызовы. Ну и разумеется выводить пользователю информацию об ошибке.

## Логика

```text
// при выборе ответа
onSelectAnswer(answerId):
    if answerLocked:
        return
    setSelectedAnswer(answerId)

// при смене вопроса
useEffect(() => {
    resetState()
    loadQuestion(questionId)
}, [questionId])

resetState():
    setIsChecked(false)
    setExplanation('')
    setSelectedAnswer(null)
    setAnswerLocked(false)
    setError('')
    setLoading(false)

// проверка ответа
onCheckAnswer():
    if selectedAnswer == null:
        disableCheckButton()
        return
    setLoading(true)
    debounce(() => {
        response = sendAnswer(selectedAnswer)
        if response.success:
            setIsChecked(true)
            showExplanation()
            setAnswerLocked(true)
        else:
            showError("Ошибка. Попробуйте позже.")
        setLoading(false)
    }, debounceTimeout)

// показывать объяснение только после проверки
showExplanation():
    if not isChecked:
        return
    loadExplanation().then(res => setExplanation(res ?? 'Нет объяснения'))
    // или показывать заглушку, если ошибка
    // или для демо режима — показать заглушку и CTA

// чтоб не показывать объяснение до проверки
onShowExplanation():
    if not isChecked:
        return showMessage("Сначала выполните проверку.")
    showExplanation()

// обработка ошибок KaTeX
onKatexError():
    showKatexErrorMessage()
```

## Edge cases и UX

- Вывести placeholder, что объяснение недоступно, пока нет ответа. Если объяснение делается по кнопке, то блокировать кнопку.
- Дать какую-нибудь подсказу, например "Используйте формулы для решения задач" чуть выше и отобразить сами формулы через KaTeX.
- Сделать "Read more" функционал + скролл с фиксированной высотой окна, либо ограничиться только скроллом с фиксированной высотой, зависит от условий, но в принципе второй достаточен.
- Сообщение об ошибке KaTeX, желательно красным цветом, также возможно не помешает кнопка перезагрузки.
- Запрещаем полностью возможность изменить ответ или показываем предупреждение, что ответ уже проверен и не даем этого сделать.
- Поверх блюра вывести сообщение в духе "Режим демо. Для полного функционала зарегистрируйтесь." и добавить кнопку “Зарегистрироваться” или “Оплатить”, а настоящее объяснение не генерировать и не хранить в демо режиме в верстке, вместо этого можно использовать "Рыбный текст" или "Lorem Ipsum", чтобы юзеры не могли через DevTools ничего достать (хотя есть способы борьбы с открытыми DevTools и я знаю многие).

