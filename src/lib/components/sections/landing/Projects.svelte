<script>
    //import images
    import arkhan from "#lib/assets/backgrounds/projects/arkhan.png";
    import karasu from "#lib/assets/backgrounds/projects/karasuBanner.png";
    import coffee from "#lib/assets/backgrounds/projects/coffee.png";
    import TransitionImage from "#lib/assets/backgrounds/PIXEL.svg";

    const projects = [
        {
            title: "Arkhan",
            description: "Arkhan is an security team division of nextfur (nextfur.net), the landing page now is down but the source is on my github.",
            image: arkhan,
            view: "https://www.github.com/1rody/arkhan-landing",
            concept: "/pageforconcept"
        },
        {
            title: "karasu",
            description: "Landing page for karasu.sh security team. ",
            image: karasu,
            view: "https://www.karasu.sh",
            concept: "/pageforconcept"
        },
        {
            title: "The best coffee",
            description: "A simple landingpage for an coffee shop, developed to show my skills using svelte and add more context to the POO project java-coffee apresentation",
            image: coffee,
            view: "https://cafein-landing.vercel.app/",
            concept: "/pageforconcept"
        }
    ];
</script>
<!--style for card hover effect only-->
<style>
    .project {
        display: flex;
        transform: .2s;
    .information {
        opacity: 0;
    }
    &:hover {
        .information {
            opacity: 100;
        }
    }
    }
</style>
<img src={TransitionImage} class="w-full dark:invert-0 invert-100 z-9 relative -mb-20" alt="transition">
<section id="projects" class=" flex-col flex min-h-screen items-center justify-center overflow-hidden bg-foreground z-9 relative lg:p-20">
    <h2 class="font-pixel  max-w-3/4 lg:text-7xl text-3xl mt-20 text-center text-background">Why design, code or work with me?</h2>
    <p class="text-center mt-5 max-w-3/4 text-background">Great design is more than visuals. It’s about creating intuitive, impactful, memorable experiences and show it to the user...</p>
    <div class="w-full pb-20  pt-10 justify-center flex">
        <a href=" " class="bg-background text-foreground p-3">View more on Project gallery</a>
    </div>
    <div id="project-section" class="relative  border-b-1 mt-30 z-10 mb-10 flex w-full flex-col overflow-hidden items-center justify-center p-5 gap-40">
    <!-- Migracao para svelte (de projects.map to #each) -->
    {#each projects as project, index (project.title)}
            <div class="flex items-center flex-wrap lg:flex-nowrap w-full justify-center  {index % 2 === 1 ? 'lg:flex-row-reverse max-h-150 flex-col lg:flex-nowrap lg:text-right' : ''}" >
            <img alt={`${project.title} project image`} src={project.image} class="lg:max-w-1/2 duration-200 hover:scale-106 lg:max-h-150 lg:w-280 overflow-hidden lg:h-160 w-full" />
            <div class="flex flex-col p-10  text-background">
                <h2 translate="no" class="lg:text-7xl uppercase  text-4xl font-black">
                    {project.title}
                </h2>
                <article class="flex flex-col w-fit lg:text-2xl gap-8 justify-between {index % 2 === 1 ? 'flex-col lg:items-end lg:w-full max-w-full justify-end' : ''}">
                    <p>{project.description}</p>
                    <a class="bg-black p-7 text-white w-fit font-geist duration-200 active:scale-90 border-1 border-black hover:bg-white hover:text-black" href={project.view}>
                        See more 
                    </a>
                </article>
            </div>
        </div>
    {/each}
    </div>

</section>