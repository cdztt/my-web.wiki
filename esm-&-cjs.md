要问我整这个网站最头疼的是什么，答案是esm和cjs的处理。

我总结了一下，在esm里可以用import导入esm和cjs，而在cjs里只能用require导入cjs而*不能*导入esm。

如果要在cjs里导入esm那只能用import()动态导入。

还有一个需要理清的就是default导出和named导出。记住：一，import foo from './foo'这条语句是import { default as foo } from './foo'的另一种形式（语法糖）。二，import * as foo from './foo'是把default和named组合包装成一个对象由foo引用。