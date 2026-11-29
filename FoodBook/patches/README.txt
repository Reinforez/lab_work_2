Файлы исправлений рассчитаны на исходный проект FoodBook из этого архива.

Применение из корня проекта:

git apply patches/fix_idor.diff
git apply patches/fix_xss.diff
Copy-Item patches/tests_after_patch.py catalog/tests.py
python manage.py test catalog --verbosity=2

