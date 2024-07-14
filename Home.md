Welcome to the StoryVerseEngineBySLT wiki!

we're working on it

How to implement mod?
paste this into build.gradle:
`**`repositories {**`
    `**maven {**`
        `**url "https://cursemaven.com"**`
        `**content {**`
            `**includeGroup "curse.maven"**`
        `**}**`
    `**}**`
    `**maven {**`
        `**name = 'GeckoLib'**`
        `**url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/'**`
        `**content {**`
            `**includeGroup("software.bernie.geckolib")**`
        `**}**`
    `**}**`
`**}`**`

`**`dependencies {**`
    `**minecraft "net.minecraftforge:forge:${minecraft_version}-${forge_version}"**`

    `**implementation fg.deobf("curse.maven:storyverse-1061764:5531604")**`
    `**implementation fg.deobf("software.bernie.geckolib:geckolib-forge-${minecraft_version}:3.0.106")**`

    `**annotationProcessor 'org.spongepowered:mixin:0.8.5:processor'**`
`**}**`
`**`**`