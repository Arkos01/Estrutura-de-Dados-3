# Estrutura-de-Dados-3
TED - O código


using System;
using System.Collections.Generic;

namespace RedeDeContatos;

public class Grafo
{
    private Dictionary<string, List<string>> _adjacencia;

    public Grafo()
    {
        _adjacencia = new Dictionary<string, List<string>>();
    }

    // Adiciona uma pessoa (vértice)
    public void AdicionarPessoa(string nome)
    {
        if (!_adjacencia.ContainsKey(nome))
        {
            _adjacencia[nome] = new List<string>();
        }
    }

    // Adiciona uma amizade (aresta)
    public void AdicionarAmizade(string pessoa1, string pessoa2)
    {
        AdicionarPessoa(pessoa1);
        AdicionarPessoa(pessoa2);

        // Conexão nos dois sentidos
        _adjacencia[pessoa1].Add(pessoa2);
        _adjacencia[pessoa2].Add(pessoa1);
    }

    // Exibe as pessoas e suas amizades
    public void Imprimir()
    {
        foreach (var pessoa in _adjacencia)
        {
            Console.WriteLine(pessoa.Key + ": " +
                string.Join(", ", pessoa.Value));
        }
    }
}

public class Program
{
    public static void Main()
    {
        Grafo rede = new Grafo();

        rede.AdicionarAmizade("Ana", "Bruno");
        rede.AdicionarAmizade("Ana", "Carlos");
        rede.AdicionarAmizade("Bruno", "Carlos");
        rede.AdicionarAmizade("Bruno", "Maria");
        rede.AdicionarAmizade("Carlos", "Pedro");

        Console.WriteLine("=== REDE DE CONTATOS ===");

        rede.Imprimir();
    }
}

