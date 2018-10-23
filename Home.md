hopen is a work-in-progress build system/task runner with first-class edges and a knowledge of context.

 - Context: hopen assumes your project is going to be used together with other projects.  Therefore, it permits those other projects to tweak your project's configuration for their needs without changing your project.

 - First-class edges: to permit tweaking, hopen edges are individually identifiable and modifiable.

Random thoughts:

- Perl might be another good implementation language (see CPAN `Graph`; [`TPath`/`TPath::Forester`](https://metacpan.org/pod/TPath::Forester) could be used to search on the [MST from `Graph`](https://metacpan.org/pod/Graph#Minimum-Spanning-Trees-(MST)) to identify edges)
