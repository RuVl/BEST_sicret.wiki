
## 1. 🎬 **ЗАПУСК ДИАЛОГА** 
**Файл:** [`handlers/commands.py`](https://github.com/RuVl/BEST_sicret/blob/main/bot/handlers/commands.py)

```python
@router.message(Command('create_document'))
async def choose_template(_: Message, dialog_manager: DialogManager):
    """Ask for a template for creation"""
    await dialog_manager.start(
        CreateByTemplate.CHOOSE_TEMPLATE,
        mode=StartMode.RESET_STACK,
        show_mode=ShowMode.DELETE_AND_SEND
    )
```

---

## 2. 🔍 **НАХОДИТ ШАБЛОНЫ**
**Файл:** [`includes/jsonschema.py`](https://github.com/RuVl/BEST_sicret/blob/main/bot/includes/jsonschema.py)

```python
def get_available_templates() -> list[str]:
    """Return available user templates"""
    
    template_names = [
        f.stem
        for f in ProjectKeys.TEMPLATES_DIR.glob('*.docx')
        if (ProjectKeys.TEMPLATES_DIR / f'{f.stem}.json').exists()
    ]
    
    return template_names
```

---

## 3. 🏗️ **СТРОИТ ФОРМУ**
**Файл:** [`includes/templates/main.py`](https://github.com/RuVl/BEST_sicret/blob/main/bot/includes/templates/main.py)

```python
def create_context(schema: dict, parent: 'BaseContext' = None, required: bool = False) -> 'BaseContext':
    from includes.templates.contexts import ObjectContext, ArrayContext, PrimitiveContext
    
    type_mapping = {
        'object': ObjectContext,
        'array': ArrayContext,
        'string': PrimitiveContext,
        'integer': PrimitiveContext,
        'number': PrimitiveContext,
        'boolean': PrimitiveContext,
        # Add other types as needed
    }
```

---

## 4. 🖨️ **ГЕНЕРИРУЕТ ДОКУМЕНТ**
**Файл:** [`includes/jsonschema.py`](https://github.com/RuVI/BEST_sicret/blob/main/bot/includes/jsonschema.py)

```python
def generate_document(template_name: str, data: dict) -> DocxTemplate:
    """Render the document from template with data"""
    
    template_path = ProjectKeys.TEMPLATES_DIR / f'{template_name}.docx'
    if not template_path.exists():
        raise FileNotFoundError(f'Template file {template_path} not found')
    
    doc = DocxTemplate(template_path)
    doc.render(data)
    return doc
```

---

## 5. 🎭 **ОСНОВНОЙ ДИАЛОГ**
**Файл:** [`dialogs/user/templates.py`](https://github.com/RuVI/BEST_sicret/blob/main/bot/dialogs/user/templates.py)

```python
template_dialog = Dialog(
    Window(  # Окно с выбором шаблона
        L10nFormat('choose-template'),
        ScrollingGroup(
            Select(
                Format('{item}'),
                id='templates_select',
                item_id_getter=lambda x: x,
                items='templates',
                on_click=on_template_selected
                # ...
            )
        )
    )
)
```