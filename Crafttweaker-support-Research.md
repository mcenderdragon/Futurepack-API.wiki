Since 32.1.x / 1.17 (maybe I will do a backport to 1.16 then also there) 

--- 

<details>
    <summary><code>mods.futurepack.research.getResearch(<name>)</code></summary>
    <samp>
        This gets you a registered research<br>
        @param <b>name</b> (String) - The research name, eg futurepack:techtable .<br>
        @return The Research Object.<br>
    </samp>
</details>
<details>
    <summary><code>mods.futurepack.research.createResearch(<name>, <x>, <y>, <icon>, <page>)</code></summary>
    <samp>
        Creates a new research<br>
        @param <b>name</b> (String) - The research name, eg futurepack:techtable.<br>
        @param <b>x</b> (int) - the X position of the research on the page.<br>
        @param <b>y</b> (int) - the Y positiob of the research on the page.<br>
        @param <b>icon</b> (IItemStack) - the ItemStack used as an icon to display.<br>
        @param <b>page</b> (ResearchPage) - The Page this research is on the ine e-Scanner.<br>
        @return The Research Object
    </samp>
</details>
<details>
    <summary><code>mods.futurepack.research.getOrCreateResearchPage(<name>)</code></summary>
    <samp>
        Gets or creates a new Researchpage object<br>
        @param <b>name</b> (String) - The research page name, eg futurepack:story.<br>
        @return The ResearchPage Object
    </samp>
</details>