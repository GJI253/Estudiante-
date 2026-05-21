package com.mycompany.controlescolar;

import java.sql.*;
import java.util.Scanner;

public class Main {

    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args) {

        int opcion;

        do {

            System.out.println("\n===== CONTROL ESCOLAR =====");
            System.out.println("1. Alta estudiante");
            System.out.println("2. Eliminar estudiante");
            System.out.println("3. Buscar estudiante");
            System.out.println("4. Registrar carrera");
            System.out.println("5. Registrar materia");
            System.out.println("6. Asignar calificación");
            System.out.println("7. Mostrar estudiantes");
            System.out.println("0. Salir");

            System.out.print("Opción: ");
            opcion = sc.nextInt();
            sc.nextLine();

            switch (opcion) {

                case 1:
                    altaEstudiante();
                    break;

                case 2:
                    eliminarEstudiante();
                    break;

                case 3:
                    buscarEstudiante();
                    break;

                case 4:
                    registrarCarrera();
                    break;

                case 5:
                    registrarMateria();
                    break;

                case 6:
                    asignarCalificacion();
                    break;

                case 7:
                    mostrarEstudiantes();
                    break;

                case 0:
                    System.out.println("Sistema finalizado");
                    break;

                default:
                    System.out.println("Opción inválida");
            }

        } while (opcion != 0);
    }

    // ============================
    // REGISTRAR CARRERA
    // ============================

    public static void registrarCarrera() {

        try {

            Connection con = ConexionBD.conectar();

            System.out.print("Nombre de carrera: ");
            String nombre = sc.nextLine();

            String sql = "INSERT INTO carreras(nombre) VALUES(?)";

            PreparedStatement ps = con.prepareStatement(sql);

            ps.setString(1, nombre);

            ps.executeUpdate();

            System.out.println("Carrera registrada");

            con.close();

        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
    }

    // ============================
    // ALTA ESTUDIANTE
    // ============================

    public static void altaEstudiante() {

        try {

            Connection con = ConexionBD.conectar();

            System.out.print("Nombre: ");
            String nombre = sc.nextLine();

            System.out.print("Matrícula: ");
            String matricula = sc.nextLine();

            System.out.print("ID Carrera: ");
            int carrera = sc.nextInt();

            String sql = "INSERT INTO estudiantes(nombre, matricula, carrera_id) VALUES(?,?,?)";

            PreparedStatement ps = con.prepareStatement(sql);

            ps.setString(1, nombre);
            ps.setString(2, matricula);
            ps.setInt(3, carrera);

            ps.executeUpdate();

            System.out.println("Estudiante registrado");

            con.close();

        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
    }

    // ============================
    // ELIMINAR ESTUDIANTE
    // ============================

    public static void eliminarEstudiante() {

        try {

            Connection con = ConexionBD.conectar();

            System.out.print("ID estudiante a eliminar: ");
            int id = sc.nextInt();

            String sql = "DELETE FROM estudiantes WHERE id = ?";

            PreparedStatement ps = con.prepareStatement(sql);

            ps.setInt(1, id);

            ps.executeUpdate();

            System.out.println("Estudiante eliminado");

            con.close();

        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
    }

    // ============================
    // BUSCAR ESTUDIANTE
    // ============================

    public static void buscarEstudiante() {

        try {

            Connection con = ConexionBD.conectar();

            System.out.print("Ingrese matrícula: ");
            String matricula = sc.nextLine();

            String sql = """
                    SELECT e.id, e.nombre, e.matricula, c.nombre AS carrera
                    FROM estudiantes e
                    JOIN carreras c
                    ON e.carrera_id = c.id
                    WHERE e.matricula = ?
                    """;

            PreparedStatement ps = con.prepareStatement(sql);

            ps.setString(1, matricula);

            ResultSet rs = ps.executeQuery();

            if (rs.next()) {

                System.out.println("\n===== ESTUDIANTE =====");
                System.out.println("ID: " + rs.getInt("id"));
                System.out.println("Nombre: " + rs.getString("nombre"));
                System.out.println("Matrícula: " + rs.getString("matricula"));
                System.out.println("Carrera: " + rs.getString("carrera"));

            } else {
                System.out.println("No encontrado");
            }

            con.close();

        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
    }

    // ============================
    // REGISTRAR MATERIA
    // ============================

    public static void registrarMateria() {

        try {

            Connection con = ConexionBD.conectar();

            System.out.print("Nombre materia: ");
            String nombre = sc.nextLine();

            String sql = "INSERT INTO materias(nombre) VALUES(?)";

            PreparedStatement ps = con.prepareStatement(sql);

            ps.setString(1, nombre);

            ps.executeUpdate();

            System.out.println("Materia registrada");

            con.close();

        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
    }

    // ============================
    // ASIGNAR CALIFICACIÓN
    // ============================

    public static void asignarCalificacion() {

        try {

            Connection con = ConexionBD.conectar();

            System.out.print("ID estudiante: ");
            int estudiante = sc.nextInt();

            System.out.print("ID materia: ");
            int materia = sc.nextInt();

            System.out.print("Calificación: ");
            double calificacion = sc.nextDouble();

            String sql = """
                    INSERT INTO calificaciones
                    (estudiante_id, materia_id, calificacion)
                    VALUES(?,?,?)
                    """;

            PreparedStatement ps = con.prepareStatement(sql);

            ps.setInt(1, estudiante);
            ps.setInt(2, materia);
            ps.setDouble(3, calificacion);

            ps.executeUpdate();

            System.out.println("Calificación registrada");

            con.close();

        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
    }

    // ============================
    // MOSTRAR ESTUDIANTES
    // ============================

    public static void mostrarEstudiantes() {

        try {

            Connection con = ConexionBD.conectar();

            String sql = """
                    SELECT e.id, e.nombre, e.matricula,
                    c.nombre AS carrera
                    FROM estudiantes e
                    JOIN carreras c
                    ON e.carrera_id = c.id
                    """;

            Statement st = con.createStatement();

            ResultSet rs = st.executeQuery(sql);

            System.out.println("\n===== LISTA =====");

            while (rs.next()) {

                System.out.println(
                        rs.getInt("id") + " | " +
                        rs.getString("nombre") + " | " +
                        rs.getString("matricula") + " | " +
                        rs.getString("carrera")
                );
            }

            con.close();

        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
    }
}# Estudiante-
