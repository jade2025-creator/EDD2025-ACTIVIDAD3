# EDD2025-ACTIVIDAD3
EDD2025
include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

#define MAX_APELLIDOS 110
#define MAX_DOCNUM 16
#define DOC_CC "CC"
#define DOC_TI "TI"
#define DOC_PA "PA" 

// Nodo para la lista enlazada de pasajeros
typedef struct passenger {
    char doc_type[4];        // tipo de documento CC, TI, PA
    char doc_number[MAX_DOCNUM]; // numero de documento
    char last_name[MAX_APELLIDOS]; // primer apellido
    int gender;              // 1: Masculino, 2: Femenino, 3: No Binario
    struct passenger* next;  // puntero al siguiente pasajero
} Passenger;

typedef struct {
    Passenger *head; // cabeza de la lista enlazada
    int size;        // tamaño de la lista
} List;

//Leer línea de entrada de forma segura
void read_line(char *str, int max_len) {
    if (fgets(str, max_len, stdin) != NULL) {
        size_t len = strlen(str);
        if (len > 0 && str[len-1] == '\n') {
            str[len-1] = '\0';
        } else {
            int c;
            while ((c = getchar()) != '\n' && c != EOF);
        }
    } else {
        str[0] = '\0';
    }
}

// inicializar la lista
void init_list(List *l) {
    l->head = NULL;
    l->size = 0;
}

// validacion de tipo de documento
int valid_doc_type(const char *s) {
    char temp[4];
    strncpy(temp, s, 3);
    temp[3] = '\0';
    for(int i = 0; temp[i]; i++){
        temp[i] = toupper((unsigned char)temp[i]);
    }
    return (strcmp(temp, DOC_CC) == 0 || strcmp(temp, DOC_TI) == 0 || strcmp(temp, DOC_PA) == 0);
}

// validar apellido (formato de función)
int valid_LastName(const char *s) {
    if (strlen(s) < 1 || strlen(s) > (MAX_APELLIDOS - 1)) {
        return 0;
    }
    for (int i = 0; s[i] != '\0'; i++) {
        // Permite letras y espacios
        if (!isalpha((unsigned char)s[i]) && s[i] != ' ') {
            return 0;
        }
    }
    return 1;
}

// validar género
int valid_Gender(int g) {
    return (g == 1 || g == 2 || g == 3);
}

// agregar pasajero al final de la lista
int agregar_pasajero(List *l, const char *doc_type, const char *doc_number, const char *last_name, int gender) {
    // Validaciones básicas antes de malloc
    if (!valid_doc_type(doc_type) || !valid_LastName(last_name) || !valid_Gender(gender)) {
        return 0; 
    }
    
    // reservar memoria para el nuevo pasajero
    Passenger *nuevo = (Passenger*)malloc(sizeof(Passenger));
    if (!nuevo) 
        return 0; // error de memoria
    
    // copiar los datos del nodo (Usando strncpy para seguridad)
    strncpy(nuevo->doc_type, doc_type, 3);
    nuevo->doc_type[3] = '\0';
    strncpy(nuevo->doc_number, doc_number, MAX_DOCNUM - 1);
    nuevo->doc_number[MAX_DOCNUM - 1] = '\0';
    strncpy(nuevo->last_name, last_name, MAX_APELLIDOS - 1);
    nuevo->last_name[MAX_APELLIDOS - 1] = '\0';
    nuevo->gender = gender; // **ASIGNACIÓN DEL NUEVO CAMPO**
    nuevo->next = NULL;

    // Si la lista está vacía, el nuevo pasajero será la cabeza
    if (l->head == NULL) {
        l->head = nuevo;
    }
    else {
        // recorremos hasta el ultimo nodo
        Passenger *actual = l->head;
        while (actual->next != NULL) {
            actual = actual->next;
        }
        actual->next = nuevo; // enlazamos el nuevo pasajero al final de la lista
    }
    
    // aumentar el tamaño de la lista
    l->size++;
    return 1; 
}

// RENOMBRADA para mostrar la lista de pasajeros
void mostrar_lista(List *l) {
    if (l->head == NULL) {
        printf("No hay pasajeros registrados en la lista de espera.\n");
        return;
    }
    printf("Lista de pasajeros registrados (En Espera): \n");
    Passenger *cur = l->head;
    int i = 1;
    while (cur) {
        printf(" %2d) %s | %s | %s | Genero: %d\n", i, cur->doc_type, cur->doc_number, cur->last_name, cur->gender);
        cur = cur->next;
        i++;
    }
}

// Reporte de Género
void reporte_genero(List *l) {
    int count_m = 0, count_f = 0, count_nb = 0, count_other = 0;
    Passenger *cur = l->head;

    printf("\n--- Reporte de Género de Pasajeros en Espera ---\n");
    
    if (l->head == NULL) {
        printf("La lista de pasajeros está vacía.\n");
        return;
    }

    // Recorrer la lista y contar por género
    while (cur) {
        switch (cur->gender) {
            case 1:
                count_m++;
                break;
            case 2:
                count_f++;
                break;
            case 3:
                count_nb++;
                break;
            default:
                count_other++; // Para datos no válidos (aunque validamos en el registro)
                break;
        }
        cur = cur->next;
    }

    // Imprimir el resumen
    printf("Total de Pasajeros en Espera: %d\n", l->size);
    printf("  - Masculino (1):     %d\n", count_m);
    printf("  - Femenino (2):      %d\n", count_f);
    printf("  - No Binario (3):    %d\n", count_nb);
    if (count_other > 0) {
        printf("  - Otros/Inválidos: %d\n", count_other);
    }
    printf("------------------------------------------------\n");
}

// FUNCIÓN FALTANTE: Eliminar el primer pasajero
Passenger *eliminar_primero(List *l) {
    if (l->head == NULL) {
        return NULL; // Lista vacía
    }
    Passenger *temp = l->head; // El nodo a eliminar
    l->head = l->head->next;   // La cabeza se mueve al siguiente nodo
    l->size--;                 // Disminuir el tamaño
    temp->next = NULL;         // Desvincular el nodo
    return temp;               // Devolver el nodo eliminado para su uso y posterior free
}

// liberar espacio en la memoria
void liberar_lista(List *l) {
    Passenger *cur = l->head;
    while (cur) {
        Passenger *temp = cur;
        cur = cur->next; 
        free(temp);
    }
    l->head = NULL;
    l->size = 0;
}

// funcion principal
int main() {
    List lista;
    init_list(&lista);

    int capacidad;
    printf("Sistema de Gestion de Pasajeros: \n");
    printf("Ingrese la capacidad maxima del avion: ");
    
    //scnaf -> scanf, y manejo de errores
    if (scanf("%d", &capacidad) != 1 || capacidad <= 0) {
        printf("Capacidad inválida. Saliendo.\n");
        return 1;
    }
    while (getchar() != '\n');

    int extra = (capacidad * 10) / 100;
    int max_tiquetes = capacidad + extra;
    printf("Capacidad real: %d asientos \n", capacidad);
    printf("Overbooking permitido: %d \n", extra);
    printf("Total maximo de pasajeros que se pueden registrar: %d \n\n", max_tiquetes);
    
    int opcion;
    int vendidos = 0, abordados = 0;

    while (1) {
        printf("\n------Menu-----\n");
        printf("1) Registrar pasajero\n");
        printf("2) Mostrar pasajeros registrados (En Espera)\n");
        printf("3) Abordar siguiente pasajero\n");
        printf("4) Abordar a todos hasta llenar el avion\n");
        printf("5) Mostrar estado actual del vuelo\n");
        printf("7) Reporte de Género\n"); 
        printf("6) Salir\n");
        printf(" Opcion: ");
        
        if (scanf("%d", &opcion) != 1) {
            printf("Entrada inválida. Intente de nuevo.\n");
            int c;
            while ((c = getchar()) != '\n' && c != EOF); // Limpiar buffer
            continue;
        }
        while (getchar() != '\n');

        if (opcion == 1) {
            if (vendidos >= max_tiquetes) {
                printf("No se pueden registrar mas pasajeros. (Limite alcanzado: %d)\n", max_tiquetes);
                continue;
            }

            char tipo[4], numero[MAX_DOCNUM], apellido[MAX_APELLIDOS];
            int gender;

            // Tipo de documento (se pide el tipo)
            while (1) {
                printf("Tipo de documento (CC, TI, PA): ");
                read_line(tipo, sizeof(tipo));
                if (valid_doc_type(tipo)) break;
                printf("Tipo de documento inválido. Debe ser CC, TI o PA.\n");
            }
            
            // Número de documento
            printf("Numero de documento: ");
            read_line(numero, sizeof(numero));
            
            // Apellido
            while (1) {
                printf("Primer apellido: ");
                read_line(apellido, sizeof(apellido));
                if (valid_LastName(apellido)) break;
                printf("Apellido inválido. Debe contener solo letras y no estar vacío.\n");
            }

            // Género NUEVO CAMPO
            while (1) {
                printf("Género (1: Masculino, 2: Femenino, 3: No Binario): ");
                if (scanf("%d", &gender) != 1) {
                    printf("Entrada inválida. Ingrese un número (1, 2, o 3).\n");
                    while (getchar() != '\n');
                    continue;
                }
                while (getchar() != '\n'); 
                if (valid_Gender(gender)) break;
                printf("Género inválido. Ingrese 1, 2, o 3.\n");
            }


            // Se llama a la función con el nuevo parámetro 'gender'
            if (agregar_pasajero(&lista, tipo, numero, apellido, gender)) { 
                vendidos++;
                printf("Pasajero registrado exitosamente. \n");
            } else {
                printf("Error al registrar el pasajero (Datos inválidos o memoria agotada). \n");
            }
        }
        else if (opcion == 2) {
            mostrar_lista(&lista); // llamaba a mostrar_lista
        }
        else if (opcion == 3) {
            if (abordados >= capacidad) {
                printf("El avión ya está lleno. (%d/%d)\n", abordados, capacidad);
                continue;
            }
            
            //Eliminación duplicada y errores tipográficos
            Passenger *p = eliminar_primero(&lista);
            
            if (!p) {
                printf("No hay pasajeros en la lista de espera para abordar. \n");
            } else {
                abordados++;
                // Mostrar también el apellido para identificar al pasajero
                printf("Abordando pasajero: %s | %s | %s \n", p->last_name, p->doc_type, p->doc_number); 
                free(p); 
            }
        }
        else if (opcion == 4) {
            int count = 0;
            //capacidad -> capacidad, eliminar_primero -> eliminar_primero
            while(abordados < capacidad) {
                Passenger *p = eliminar_primero(&lista);
                if(!p)
                    break;
                
                abordados++;
                count++;
                printf("Abordando pasajero: %s | %s | %s \n", p->last_name, p->doc_type, p->doc_number);
                
                free(p); //fee(p) -> free(p)
            }
            
            if (count == 0 && abordados < capacidad) 
                printf("No hay pasajeros en la lista de espera para abordar. \n");
            else if (count == 0) // Ya se sabe que abordados >= capacidad por el continue anterior
                printf("El avión ya estaba lleno. \n");
            else
                printf("%d pasajeros abordaron. \n", count);
        }
        else if (opcion == 5) {
            printf("\n Estado actual del vuelo: \n");
            printf(" Capacidad real: %d\n", capacidad);
            printf(" Maximo con overbooking: %d\n", max_tiquetes);
            printf(" Registrados (Vendidos): %d\n", vendidos);
            printf(" Abordados: %d\n", abordados);
            printf(" En espera: %d\n", lista.size);
        }
        else if (opcion == 7) { // NUEVA OPCIÓN
            reporte_genero(&lista);
        }
        else if (opcion == 6) {
            printf(" Liberando memoria...\n");
            liberar_lista(&lista);
            printf(" Saliendo del sistema. \n");
            break;
        }
        else {
            printf("Opción no válida. vuelva a intentarlo.\n");
        }
    }
    
    return 0;
}
