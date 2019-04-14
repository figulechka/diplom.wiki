Всё рассказано [тут](https://aboutreact.com/example-of-pre-populated-sqlite-database-in-react-native/)

Если коротко, то для андроида надо бинарь с sqlite-базой положить по пути `android/app/src/main/assets/www/<db_name>`;

Потом в коде подрубиться к ней:
```typescript
// @ts-ignore - в тайпинге ошибка, он требует поля location, а по доке оно в этом случае не нужно
const db: SQLite.SQLiteDatabase = SQLite.openDatabase({
	name: '<db_name>',
	createFromLocation: 1,
	readOnly: true
}, () => {
	Alert.alert('DB successfully opened');
}, (e: SQLError) => {
	Alert.alert(`Error while opening DB: ${e.message}`);
});
```