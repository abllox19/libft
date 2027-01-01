# libft - la bibliothèque C de l'école 42

Bibliothèque C écrite pendant le tronc commun de l'école 42, avec deux ajouts : ft_printf et get_next_line.

## Ce qu'elle contient

- **Fonctions de la libc** : ft_memset, ft_bzero, ft_memcpy, ft_memmove, ft_memchr, ft_memcmp, ft_strlen, ft_strlcpy, ft_strlcat, ft_strchr, ft_strrchr, ft_strncmp, ft_strnstr, ft_atoi, ft_atol, ft_calloc, ft_strdup
- **Fonctions supplémentaires** : ft_substr, ft_strjoin, ft_strtrim, ft_split, ft_itoa, ft_strmapi, ft_striteri, ft_putchar_fd, ft_putstr_fd, ft_putendl_fd, ft_putnbr_fd
- **Listes chaînées** : ft_lstnew, ft_lstadd_front, ft_lstsize, ft_lstlast, ft_lstadd_back, ft_lstdelone, ft_lstclear, ft_lstiter, ft_lstmap
- **ft_printf** : gère %c, %s, %p, %d, %i, %u, %x, %X et %%
- **get_next_line** : lecture ligne par ligne sur un descripteur de fichier, avec BUFFER_SIZE réglable (10 par défaut)

## Compilation

    make

Le Makefile produit libft.a. Pour l'utiliser dans un programme :

    cc main.c libft.a

make clean, make fclean et make re sont aussi disponibles.

## Structure

Tous les fichiers sont à la racine, avec un seul en-tête, libft.h, qui déclare l'ensemble des fonctions.
