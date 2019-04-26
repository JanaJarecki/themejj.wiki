This wiki explains how to use `themejj()` and gives examples of how it looks.

# Setup
```{r}
    # uncomment the first two lines if needed
    # install.packages("devtools")
    # install_github("janajarecki/themejj")
    library(themejj) 
    theme_set(themejj()) # set theme globally
```

## Lineplot
<img src = "https://user-images.githubusercontent.com/9809311/56807721-ecf8f100-682f-11e9-925b-71745beb503e.png" width = "30%">

```{r}
    data(mtcars)
    ggplot(mtcars, aes(mpg, wt)) +
      geom_point(size = 2, 
                fill="#83AEB2",
                color="#AEAEB7",
                alpha = .6) +
      geom_smooth(method = lm, alpha = .2, color = "black") +
      labs(title = 'Line Plot', caption = 'Source: mtcars',
          subtitle="Miles Per Gallon and Weight")
```

## Boxplot + Dotplot
<img src = "https://user-images.githubusercontent.com/9809311/56807723-ed918780-682f-11e9-9f66-451a19b1e67d.jpg" width = "30%">
```{r}
    data(ToothGrowth)
    ToothGrowth$dose <- as.factor(ToothGrowth$dose)
    ggplot(ToothGrowth, aes(dose, len)) +
      geom_dotplot(binaxis='y', 
                     stackdir='center', 
                     dotsize = 1, 
                     fill="#83AEB2",
                     color="#AEAEB7",
                     alpha = .6) +
        geom_boxplot(alpha = .1, width = .5) + 
        labs(title="Box plot + Dot plot",
          caption="Source: ToothGrowth",
          subtitle="A subtitle")  
```

## Densityplot
<img src = "https://user-images.githubusercontent.com/9809311/56807725-ed918780-682f-11e9-9ac7-cba560047752.png" width = "30%">

    data(iris)
    ggplot(iris, aes(Sepal.Length, color = Species)) +
      geom_density() +
      scale_color_viridis_d() +
      labs(title = "Density Plot",
           caption = 'Source: iris',
          subtitle="A subtitle")



## Facets (facet = TRUE)
<img src = "https://user-images.githubusercontent.com/9809311/56808053-e028cd00-6830-11e9-982d-de2c47e0ca05.jpg" width = "65%">

    data("midwest", package = "ggplot2")
    ggplot(midwest, aes(x=area, y=poptotal)) + 
        geom_point(aes(col=state, size=popdensity), alpha = .3) + 
        geom_smooth(method="loess", se=F, color="black") + 
        xlim(c(0, 0.1)) + 
        ylim(c(0, 500000)) + 
        labs(subtitle="Area versus Population", 
             y="Population", 
             x="Area", 
             title="Scatterplot", 
             caption = "Source: midwest") +
        facet_wrap(~state) +
        scale_color_viridis_d() +
        themejj(facet = TRUE)