=== PULSE VISUAL CLIENT (Minecraft 1.21.4 Fabric) ===

ВАЖНО: Просто переименовать этот .zip в .jar НЕЛЬЗЯ — Minecraft нужны скомпилированные .class файлы.
Собрать готовый .jar из этого архива очень просто:

1. Установи Java 21 (JDK 21 от Adoptium / Oracle).
2. Установи IntelliJ IDEA Community Edition (бесплатная).
3. Распакуй этот архив в любую папку (например, C:\PulseVisualClient).
4. Открой IntelliJ IDEA -> Open -> выбери папку с проектом.
5. Подожди 2–3 минуты, пока Gradle автоматически скачает библиотеки Fabric.
6. Справа в IDEA открой вкладку Gradle (значок слона) -> Tasks -> build -> дважды кликни на "build".
7. Готовый мод появится в папке: build/libs/pulse-visual-client-1.0.0.jar
8. Скопируй его в .minecraft/mods/ (вместе с Fabric API для 1.21.4).

Управление в игре:
- Right Shift — открыть красивое меню ClickGUI (переключение модулей и смена тем оформления).
