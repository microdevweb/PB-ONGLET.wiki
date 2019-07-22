## Classes
* LinearColors
    * CONSTRUCTOR
        * newLinear(horiszontal.b = #False)
    * PUBLIC
        * free()
        * addColor(color,position.f)

* Onglet
    * CONSTRUCTOR
        * newOnglet(containerId,backGroundColor,innerBackColor,innerFrontColor,panelTitleColor,*linearColor,*linearActiveColor)
    * GETTERS
        * getLinear()
        * getActiveLnear()
    * SETTERS
        * setPanelFont(font)
    * PUBLIC
        * free()
        * build()
        * addPanel(panel)

*  Panel
    * CONSTRUCTOR
        * newPanel(title.s,actif.b = #False)
    * GETTERS
        * getTitle.s()
        * isActif.b()
        * getData()
    * SETTER
        * setTitle(title.s)
        * setActif(state.b)
        * setData(pData)
    * PUBLIC
        * setCallback(callback)
        * addContent(content)

* __content **abstract class**
     * GETTERS
         * getData()
    * SETTERS
         * setData(pData)
         * setCallback(callback)
         * setHelpText(text.s)
    * PUBLIC
         * setShorcut(shortCut)

* Icon **Extends __content**
    * CONSTRUCTOR
        * newIcon(image)
    * GETTERS
        * isDisable()
    * SETTERS
        * setDisable(state.b)
