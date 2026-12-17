مراجعة Lab 7: الـ Remote-tracking Branches والـ Fetch والـ Pull

هذا الملف فيه كل اللي طبقناه على مشروع StudentSystem، مع شرح كل أمر، وشلون ممكن يجي بالامتحان، والفخاخ اللي وقعنا بيها.

أولاً: الفكرة الأساسية
الـ remote-tracking branch هو مثل origin/master: نسخة محفوظة بجهازك لآخر حالة شافها Git للفرع اللي على GitHub.
الاسم يتكون من جزئين: الـ origin هو اسم الـ remote (يعني GitHub)، والـ master هو اسم الفرع اللي ينتابع.
الـ origin/master ما يتحدث لحاله: يتحدث بس لما Git يحچي ويا GitHub، يعني مع clone أو fetch أو pull.
عندنا ثلاث مراجع: الـ master على GitHub، والـ origin/master بجهازك (آخر حالة معروفة)، والـ master المحلي (اللي تشتغل عليه).

الجملة الذهبية: Fetch updates knowledge; merge updates the working branch الترجمة: الـ fetch يحدّث معرفة Git بالـ GitHub، والـ merge يحدّث فرعك اللي تشتغل عليه.

ثانياً: الأوامر وشنو يسوي كل واحد
عرض الفروع
الأمر git branch: يعرض الفروع المحلية بس، والنجمة على الفرع اللي انت عليه.
الأمر git branch -r: حرف r من remote، يعرض الـ remote-tracking branches بس، مثل origin/master.
الأمر git branch -a: حرف a من all، يعرض المحلية والـ remote سوا، والـ remote تطلع مكتوبة remotes/origin/master.
الأمر git branch -vv: يعرض كل فرع محلي ووياه رقم آخر commit وأي فرع remote يتابعه، مثل [origin/master: behind 1].
الحالة والتاريخ
الأمر git status: يقارن الـ master المحلي بالـ origin/master اللي على جهازك، وما يسأل GitHub.
الأمر git log --oneline --all: يعرض تاريخ كل الفروع، كل commit بسطر، ويبين وين الـ HEAD والـ master والـ origin/master.
الأمر git log --oneline origin/master: يعرض تاريخ الـ origin/master بدون ما تنتقل له.
جلب التحديثات
الأمر git fetch origin: ينزل الـ commits الجديدة من GitHub ويحدّث الـ origin/master بس. الـ master المحلي وملفاتك ما يتغيرون، وما يصير merge.
الأمر git fetch origin master: نفس الشي بس لفرع master وحده.
مراجعة التعديلات قبل الدمج
الأمر git log master..origin/master --oneline: يعرض الـ commits الموجودة بـ origin/master وما موجودة بـ master، يعني الجديد بس.
الأمر git diff master origin/master -- README.md: يعرض الفرق داخل الملف. علامة - يعني سطر انحذف، وعلامة + يعني سطر انضاف. وما يغير أي شي.
إذا طلعت علامة : بآخر الناتج: اضغط q حتى تطلع.
تجربة نسخة GitHub بدون دمج (Detached HEAD)
الأمر git switch --detach origin/master: ينقل الـ HEAD على commit الـ origin/master مباشرة، فتشوف ملفات GitHub بجهازك والـ master ما يتغير.
الأمر git checkout origin/master: يسوي نفس الشي.
الأمر git switch master: يرجعك للوضع الطبيعي.

الفرق بين الحالتين:

الـ Attached HEAD (الطبيعي): الـ HEAD يأشر على فرع مثل master، وأي commit جديد يحرك الفرع لگدام.
الـ Detached HEAD: الـ HEAD يأشر على commit مباشرة مو على فرع، فتگدر تفحص وتجرب نسخة معينة، وأي commit جديد ما يحرك أي فرع. وهذا وضع طبيعي مو خطأ.
الدمج والسحب
الأمر git merge origin/master: يدمج تعديلات GitHub بالـ master المحلي، ويطلع Fast-forward إذا ما عندك تعديلات خاصة بيك.
الأمر git pull: يساوي git fetch وبعده git merge، يعني يحدّث الـ origin/master والـ master والملفات مرة وحدة.
الأمر git pull origin master: نفسه بس تحدد الـ remote والفرع بنفسك. وبدون كلمات يستخدم الـ upstream المربوط.
القاعدة: سوي git pull قبل أي git push، حتى تسحب شغل غيرك وتحل التعارضات قبل ما ترفع.
مسح الفروع
الأمر git push origin --delete feature: يمسح فرع feature من GitHub، والـ origin/feature بجهازك ينمسح وياه لحاله.
الأمر git branch -d feature: يمسح الفرع المحلي.
الأمر git branch --delete --remotes origin/feature: يمسح الـ remote-tracking من جهازك بس، والفرع يبقى على GitHub، وإذا سويت git fetch يرجع.
انتبه: الملزمة كاتبة -- delete بمسافة وهذا غلط طباعي، والصحيح --delete لزگة.
إدارة الـ remote
الأمر git remote -v: يعرض الـ remotes وروابطها.
الأمر git remote rename origin upstream: يغير اسم الـ remote من origin إلى upstream.
الأمر git remote remove origin: يمسح الـ remote.
الأمر git remote add origin الرابط: يضيف remote من جديد.
الأمر git branch -u origin/master: يربط الفرع الحالي بـ origin/master كـ upstream.
ثالثاً: اللاب خطوة خطوة مثل ما طبقناه
الخطوة 1: سوينا repository اسمه StudentSystem ويا README، وغيرنا اسم الفرع من main إلى master من View all branches ثم Rename branch، وعدلنا الـ README إلى Version 1.0 وهذا هو C1.
الخطوة 2: git clone --branch master https://github.com/JoAli21/StudentSystem.git ثم cd StudentSystem ثم code . والـ clone سوى master وorigin/master وربطهم.
الخطوة 3: git branch وgit branch -r وgit branch -a وgit branch -vv لعرض الفروع.
الخطوة 4: git log --oneline --all طلع HEAD -> master, origin/master, origin/HEAD على نفس السطر، وgit status طلع up to date.
الخطوة 5: من GitHub عدلنا الـ README إلى Version 2.0 مع New Feature: Student Registration، وهذا C2، وما سوينا fetch.
الخطوة 6: git status المفروض يطلع up to date، لأنه يقارن بالـ origin/master المحلي اللي بعده على C1 وما يسأل GitHub.
الخطوة 7: git fetch origin حدّث الـ origin/master إلى C2، والـ master بقى C1.
الخطوة 8: git status طلع behind 'origin/master' by 1 commit, and can be fast-forwarded، وgit branch -vv طلع [origin/master: behind 1].
الخطوة 9A: git log master..origin/master --oneline طلع الـ commit الجديد بس.
الخطوة 9B: git diff master origin/master -- README.md طلع -Version 1.0 بالأحمر والأسطر الجديدة بالأخضر.
الخطوة 9C: git switch --detach origin/master ثم git status طلع HEAD detached at origin/master والـ README صار Version 2.0، وبعدها git switch master رجعنا.
الخطوة 10: git merge origin/master طلع Fast-forward والـ README صار Version 2.0.
الخطوة 11: git status طلع up to date، والـ log بيّن الكل على نفس الـ commit.
الخطوة 12: من GitHub عدلنا الـ README إلى Version 3.0 مع New Feature: Student Search ورسالة الـ commit Add student search feature، وهذا C3.
الخطوة 13: git status طلع up to date، وبعدها git pull جاب C3 وحدّث الـ master والملف، وبعدها git log --oneline --all بيّن الكل على C3.
ناتج الـ pull بيه جزئين، وهذا دليل إن pull = fetch + merge
السطر 7e70784..4aa2a4c  master -> origin/master: هذا جزء الـ fetch، تحدّث الـ origin/master.
السطران Updating 7e70784..4aa2a4c وFast-forward: هذا جزء الـ merge، تحدّث الـ master.
جدول حركة المراجع (سلايد 43)
بعد الـ Clone: الـ GitHub master على C1، والـ origin/master على C1، والـ master المحلي على C1.
بعد التعديل على GitHub: الـ GitHub على C2، والـ origin/master على C1، والـ master على C1.
بعد الـ Fetch: الـ GitHub على C2، والـ origin/master على C2، والـ master على C1.
بعد الـ Merge: الكل على C2.
رابعاً: شلون يجي بالامتحان
إذا گالت List all local and remote branches: تكتب git branch -a
إذا گالت Show only the remote-tracking branches: تكتب git branch -r
إذا گالت Show which remote branch your local branch is tracking: تكتب git branch -vv
إذا گالت Download the latest changes without merging: تكتب git fetch origin
إذا گالت Show how many commits your branch is behind: تكتب git status أو git branch -vv
إذا گالت Show the new commits on the remote only: تكتب git log master..origin/master --oneline
إذا گالت Compare README.md between local and remote: تكتب git diff master origin/master -- README.md
إذا گالت Inspect the remote version without merging: تكتب git switch --detach origin/master
إذا گالت Integrate the remote changes: تكتب git merge origin/master
إذا گالت Fetch and merge in one command: تكتب git pull
إذا گالت Delete the branch feature from GitHub: تكتب git push origin --delete feature
إذا گالت Delete only the remote-tracking branch: تكتب git branch --delete --remotes origin/feature
إذا گالت Rename the remote origin to upstream: تكتب git remote rename origin upstream
أسئلة شفهية ممكنة
سؤال: Why does git status say up to date while GitHub has a new commit الجواب: لأن git status يقارن بالـ origin/master المحلي وما يسأل GitHub.
سؤال: What is the difference between fetch and pull الجواب: الـ fetch يحدّث الـ origin/master بس، والـ pull يسوي fetch وبعده merge فيحدّث الـ master والملفات.
سؤال: What is a detached HEAD الجواب: الـ HEAD يأشر على commit مباشرة بدل ما يأشر على فرع.
سؤال: Is origin/master updated automatically الجواب: لا، بس مع clone أو fetch أو pull.
سؤال: What does fast-forward mean الجواب: الـ master يتقدم مباشرة لـ origin/master بدون merge commit، لأنه ما عنده تعديلات خاصة بيه.
خامساً: الفخاخ اللي وقعنا بيها
الـ VS Code يسوي fetch لحاله: إذا الـ status طلع behind قبل ما تسوي fetch، فالسبب خاصية git.autofetch. تطفيها من Settings بالبحث عن autofetch وتخليها false.
خطأ 403 ويا denied to ali1231029-cloud: يعني Git يرفع بحساب ثاني. الحل gh auth status حتى تشوف الحساب، وبعدين gh auth login وتسجل بـ JoAli21، وللتبديل بين الحسابات gh auth switch.
خطأ remote ref does not exist: يعني الفرع ما موجود على GitHub أصلاً.
خطأ '.' is not a valid branch name: نقطة زايدة بآخر الأمر.
خطأ 'lis' was not matched: حرف ناقص بالأمر.
رسالة الـ commit على GitHub: إذا ما كتبتها تبقى Update README.md، وبالامتحان اكتب الرسالة المطلوبة بالضبط.
ترتيب الأسطر بالـ README: انتبه تكتبها بنفس الترتيب المطلوب.
الـ Markdown يجمع الأسطر: إذا ما بين الأسطر سطر فارغ تطلع بسطر واحد بالعرض، والملف نفسه صحيح.
